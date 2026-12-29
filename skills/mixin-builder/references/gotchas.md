# Gotchas — ranked war stories (symptom → cause → fix)

Ordered by how often they bite (16–26 added 2026-10-12–2026-12-29, not yet ranked). Each entry: what you see, why it happens, the fix, and how to prevent it. Error-code lookups: `common-errors.md`. Deeper domain context: linked references.

## 1. Blaze retransmit storm → gateway IP block

**Symptom:** every inbound message arrives 10–30×; frame rates of thousands/minute; ~70-minute reconnect storms; eventually your server IP is blocked *per gateway* (bot works from other IPs, dies from yours).
**Cause:** not acking `ACKNOWLEDGE_MESSAGE_RECEIPT` (or acking frames you never processed and crashing mid-loop). The gateway treats un-acked as undelivered and re-sends, forever.
**Fix:** ack every frame your handler processed — after processing, not before (Node: `blaze-client.mjs` in the echo scaffold acks after the handler and adds jittered backoff — `7.7.2` fixed `7.6.0`'s missing User-Agent `10006` bug, see #19; `SyncAck() bool` in Go `BlazeListener`, `blaze_ack_policy :after_handler` in the Ruby Puma plugin) — plus one global reconnect backoff (1s→2s→…→60s, jitter). Handlers stay idempotent on `message_id` because at-least-once redelivery is a design property, not a bug.
**Evidence:** ohmy.xin incident 2026-09-28 (5,794 frames/min observed). Details: `blaze.md` § ACK semantics, § Reconnect doctrine, § Case study.

## 2. Change-UTXO not yet spendable → "insufficient" with balance showing

**Symptom:** balance queries show enough, but the send fails with `insufficient total input outputs` (Go: `UtxoInsufficientError`) — classically right after another send (fee tx after a withdrawal, second entry of an invoice, batch payouts).
**Cause:** UTXO model — the change output of the just-submitted transaction isn't in your unspent set yet (pending state / same-input conflict). "Balance" is Σ unspent, not a number you can re-spend instantly.
**Fix:** bounded retry with the **same trace/request id** (Go: `SendTransactionUntilSufficient` retries every 2s), or pre-consolidate before batching. Never widen the amount or rotate the trace to "make it go through".
**Prevent:** sequential payouts with per-step confirmation, or a UTXO allocator that reserves outputs. `payments.md` § Dust & consolidation.

## 3. Duplicate outgoing transfer after a retry

**Symptom:** user paid twice; two snapshots with different traces for one intent.
**Cause:** retry loop generated a new `trace_id`/`request_id` per attempt. The network dedupes *per id* — new id = new transaction.
**Fix:** derive the trace deterministically from the business intent (uuid v5 over `intent:order_id`), persist it before the first attempt, reuse it across process restarts. Idempotency is your job; the network only makes it *possible*.
**Prevent:** ledger constraint on trace before send; `custody-and-ops.md` § Rate limits & retries.

## 4. Amount corruption at 8 decimals

**Symptom:** amounts off by tiny amounts; `20120 Transfer amount too small` or user credited 0.09999999.
**Cause:** floats. JS `Number` (or Go `float64`) through JSON parse/format rounds; 8-decimal assets overflow binary fractions.
**Fix:** decimal strings end-to-end (`"0.00000001"`); Go `decimal`/`common.Integer`, Node `BigNumber` (SDK-internal), Ruby `BigDecimal`. Parse API amounts as strings, never re-serialize through float.

## 5. `SYSTEM_ACCOUNT_SNAPSHOT` trusted for Safe payments

**Symptom:** credits missed (or double) for Safe transfers; bot "didn't notice" payments it received.
**Cause:** `SYSTEM_ACCOUNT_SNAPSHOT` fires for *legacy* transfers only. Safe money movement surfaces via `SYSTEM_SAFE_SNAPSHOT` on Blaze and `/safe/snapshots` on REST — and Blaze frames can be redelivered.
**Fix:** Blaze = trigger, `/safe/snapshots` = truth, credit-once keyed on `snapshot_id`. `reconciliation.md` § Credit-once pattern.

## 6. Withdrawal fee surprise — two transactions, not one

**Symptom:** withdrawal "succeeded" but nothing left the chain; or fee tx rejected (`20124`/`20135`); or you paid a fortune in the withdrawal asset because you didn't branch.
**Cause:** fee branching — if the fee is quoted in the withdrawal asset, one tx carries [destination, cashier-fee, change]; if quoted in the *chain* asset, you must send **two** linked transactions (withdrawal + fee referencing the withdrawal raw hash).
**Fix:** quote per call (`GET /safe/assets/:id/fees?destination=`), branch on which asset the fee is in; Go `SendWithdrawal` returns a slice whose length tells you the branch. Fresh quote every withdrawal. `payments.md` § Withdrawals.

## 7. Destination first output, no ghost key — withdrawal builds "weird"

**Symptom:** hand-built withdrawal rejected at verify; or works but fee lands wrong.
**Cause:** withdrawal layout is fixed: output 0 = chain destination (`Destination`+`Tag`, **no ghost key**, type 161), then cashier fee, then change.
**Fix:** use SDK withdrawal builders (`SendWithdrawal` / Node pattern in `payments.md`); don't compose it from a transfer template.

## 8. Wrong-chain / malformed withdrawal destination = gone

**Symptom:** `30102 Invalid address format` (best case) or funds left, never arrived (worst case).
**Cause:** Mixin validates format loosely per chain; tag/memo semantics (XRP/XLM/etc.) are chain-specific; nothing maps addresses to chains for you.
**Fix:** validate destination per chain *before* building (checksum, prefix, length), require tag when the chain uses one, address-book entries (`CreateAddress`) for recurring destinations, small-value first send. Safety rail #5.

## 9. Ghost key index/hint mismatch → send to wrong-looking output

**Symptom:** transfer verifies but recipient says they never got it; or verify rejects with view-key count mismatch.
**Cause:** ghost keys are per (receivers, **index**, hint). Index must equal the output slot; receivers get sorted; hint derives from the trace. Reused hint across different traces, or index drift after appending a change output, breaks the mapping.
**Fix:** build recipients first (incl. change), then request ghost keys with index = array position, hint derived from the single trace (`UniqueObjectId(trace, "OUTPUT", i)` pattern); assert `views.length == inputs.length` before signing. `payments.md` § Sending money.

## 10. Blaze handler receives every message twice (benign case)

**Symptom:** duplicates right after a deploy/restart, then stops.
**Cause:** redelivery of un-acked messages from before the restart (at-least-once covenant) — *not* a bug if your handler is idempotent; it's the system working.
**Fix:** dedupe on `message_id` in the handler (or a short-lived seen-cache); if duplicates never stop, see gotcha #1.
**Distinguish:** duplicates that persist = ack bug; duplicates only around restarts = redelivery, expected.

## 11. Extra > 256 bytes silently unsupported

**Symptom:** MTG/Computer operations with big payloads fail at build or verify.
**Cause:** general tx `extra` cap is 256 B (kernel limit; Go `object.go` errors `too large extra`).
**Fix:** storage-entry pattern — XIN storage tx carries the payload (cost `ceil(len/1024) × 0.0001 XIN`), operational tx references its hash. Node: `attachStorageEntry`; Go: `CreateObjectStorageTransaction`. `payments.md` § Large extras.

## 12. Go SDK "missing" functions that older guides cite

**Symptom:** code from a 2024–2026 blog/agent transcript won't compile: `PostMessage2`, `SelectOutputsForRecipients`, `SafeSnapshotsRead`, `GetMe`, `ParticipantsConversation`, `BuildSafeTransaction`…
**Cause:** those names never existed (or refer to other SDKs). A known failure mode of Mixin skill/blog content — ~25 fabricated Go names in the audited prior set.
**Fix:** resolve from installed source per `sdk-map.md`; real names there; `compatibility.md` explains how they were verified.

## 13. `429 Too Many Requests` under load

**Symptom:** bursts of `202 + 429` after batch jobs; no published rate-limit numbers anywhere.
**Cause:** Mixin throttles per token/app; the docs document the code and nothing else.
**Fix:** global token bucket + exponential backoff honoring 202/429; batch REST where the API allows (`PostMessages`, `sendTransactions` arrays); keep Blaze as the push channel instead of polling `/safe/snapshots` hot. `custody-and-ops.md` § Rate limits & retries.

## 14. Sequencer rejection on first-ever send

**Symptom:** fresh bot's transfers rejected; `/safe/me` shows not registered.
**Cause:** Sequencer registration (TIP PIN + `POST /safe/users`) is a hard prerequisite — bots created before the Sequencer era don't have it implicitly.
**Fix:** TIP migrate (`identity-and-keys.md` § TIP PIN) then register (§ Sequencer registration); `client.safe.checkRegisteration()` / `GET /safe/me` to verify: check `has_safe === true`, since an unregistered bot gets a normal user object back.

## 15. `mixin://pay` link opens empty sheet

**Symptom:** pay URI renders but amount/asset missing.
**Cause:** unescaped parameters (memo with `&`/space breaks the query), float-formatted amount, or recipient given as mainnet address where a UUID/MIX was expected.
**Fix:** URL-encode every value, decimal-string amounts, recipient as uuid / MIX / members+threshold per `buildMixinOneSafePaymentUri`. `schemas.md` §2, §6.

## 16. "User paid USDT but the order isn't paid" — wrong-chain asset

**Symptom:** a snapshot for the right amount arrives, but your matcher rejects it; or worse, it accepts a payment in an asset you can't withdraw where you expected.
**Cause:** one symbol, many assets. USDT on Ethereum, Tron, Polygon, BSC, Solana… each has its own `asset_id` and `chain_id`. Matching or hardcoding by `symbol` conflates them.
**Fix:** key orders and pay links on `asset_id`; confirm each hardcoded id once with `GET /safe/assets/:id` (`symbol`, `chain_id`, `asset_key` = contract address). Wrong-asset payments go to the refund branch. `concepts.md` § Asset model, `reconciliation.md` § Order payments.

## 17. Payment watcher stops seeing new payments after the first page

**Symptom:** the first poll credits the latest payments, then nothing new ever arrives, even though `/safe/snapshots` without an offset shows them. Or the stored cursor moves *backwards* in time.
**Cause:** paging `order=DESC` from a `created_at` offset returns rows *older* than the cursor; reversing the page and advancing to its newest row walks the cursor backwards.
**Fix:** `order=ASC&offset=<cursor>`, drain until a short page, inclusive offset + `UNIQUE(snapshot_id)`, assert each page is ascending. Check the server's behavior with `scripts/probe.mjs snapshots`. `reconciliation.md` § Cursor management.

## 18. 401 on every call with a freshly downloaded keystore

**Symptom:** `401 Unauthorized` from the first request; or the Node SDK throws on signing; or a "missing app_id" error.
**Cause:** legacy keystore shape (`client_id`, `private_key` base64url, `pin_token`) fed to code expecting `app_id`, `session_private_key` hex, `server_public_key`.
**Fix:** map the fields (`identity-and-keys.md` § Keystore formats), or let `probe.mjs` / Ruby `MixinBot.configure` accept both. Verify with `node scripts/probe.mjs me --keystore ks.json` before writing any code.

## 19. `10006 Update required` from a hand-rolled HTTP client or old Node Blaze SDK

**Symptom:** every signed request from your own `fetch` code returns HTTP 202 `{"code":10006,"description":"Update required."}`, while SDK REST calls with the same keystore work. Or a Node bot using `@mixin.dev/mixin-node-sdk` ≤ `7.6.0`'s `BlazeKeystoreClient` never receives a single message and logs nothing (the WebSocket handshake gets the same 202 and waits forever). Desktop clients requesting deprecated scopes like `PHONE:WRITE` can also trigger `10006` (`flutter-app` `824a006a`). Easy to misread as a broken keystore or dashboard setting.
**Cause:** `api.mixin.one` and `blaze.mixin.one` check `User-Agent`. Missing, `node` (Node's `fetch` default) and `x` are rejected; `name/version` strings such as `my-bot/1.0`, `Go-http-client/1.1`, `axios/1.7.9` pass. Node's `ws` library sends none unless explicitly set (live-checked 2026-10-13; fixed in Node SDK `7.7.2` with default `mixin-node-sdk/7.7.2` and `BlazeOptions.userAgent`).
**Fix:** set an explicit `User-Agent` such as `my-bot/1.0` on every HTTP request and WebSocket handshake, and drop unneeded scopes like `PHONE:WRITE`. Go v4 (`bot.SetUserAgent("my-app/1.0")`, now also sent on Blaze with a warning if default/empty), Ruby (`mixin_bot/<version>`), Node SDK `7.7.2+`, and Dart 2.0+ already send a UA. For Node Blaze, `assets/scaffold-bot-echo/node/blaze-client.mjs` is still preferred for backoff, clean `stop()`, and `X-Request-Id`. `common-errors.md` 10006.

## 20. Bot suddenly receives only ciphertext — `ENCRYPTED` capability

**Symptom:** a bot that worked on `PLAIN_*` starts receiving `ENCRYPTED_TEXT`/`ENCRYPTED_IMAGE`…; `data_base64` no longer decodes to readable payloads.
**Cause:** the app dashboard was granted the `ENCRYPTED` capability — Messenger then sends user→bot messages as `ENCRYPTED_*` (session-encrypted) instead of `PLAIN_*` (verified ios-app@master `SendMessageService+Sending.swift`). The capability is opted into per app, often without realizing the inbox contract changes with it.
**Fix:** either implement the encrypted-message pipeline (messaging.md §5: `POST /sessions/fetch`, ECDH per-session keys, AES-CBC body) or have the capability removed. Same family: `GROUP` capability routes group `@700xxxx ` text to the bot directly. When reading the app object over raw REST, accept **both** `capabilites` (the wire key — iOS + official Dart SDK) and `capabilities` (modern Android VO).

## 21. APP_CARD silently renders nothing — missing `shareable` in new-style cards

**Symptom:** a new-style card (no legacy `action`) sends fine but the recipient's iOS client shows no card at all.
**Cause:** iOS decodes V1 cards with `shareable` as a **required** key (`AppCardData.V1Content.init(from:)`, ios-app@master) — omit it and the whole payload fails to decode. Docs describe it as optional-with-default, which iOS does not honor.
**Fix:** always include `"shareable": true|false` in V1 cards (and remember forwarding additionally requires every action to be a `mixin`/`http`/`https` URL — `input:` actions make the card unforwardable). Legacy `action`-style cards don't need it.

## 22. Double top and bottom safe-area padding in Android Mixin immersive WebView

**Symptom:** in Mixin Messenger Android immersive mode, a blank ~44–50 px strip appears above the web navbar (pushing the header below Mixin's top-right `••• | ×` capsule and pushing top-anchored toasts down) **and** an extra ~16–24 px blank band appears below the bottom tab bar or fixed composer bar.
**Cause:** `WebActivity.kt` calls `SystemUIManager.setSafeContainerPadding`, which pads native `binding.container` by **both** `statusBars().top` and `navigationBars().bottom` (and `WebFragment.kt` `applySafeTopPadding` pads `statusBars().top`), returning `WindowInsetsCompat` unconsumed. With `viewport-fit=cover`, Chromium WebView still exposes both `env(safe-area-inset-top)` and `env(safe-area-inset-bottom)`, causing double padding. On unfolded foldables/tablets, Android also leaves left/right insets unconsumed (`SystemUIManager.kt` consumes side insets only in phone landscape). On iOS, `WebView.xib` pins `webViewWrapperView.top` below `statusBarBackgroundView` but pins `bottom` to `superview.bottom` (`contentInsetAdjustmentBehavior = .never`), so iOS double-pads the top only and still **needs** `env(safe-area-inset-bottom)`. On Desktop (`380×750` min/default window), immersive mode puts a `28px` native drag strip above the webview and overlays the `88×32` capsule at `top: 6px, right: 6px` — matching Android's `44px` topbar and `104px` right clearance.
**Fix:** define `--safe-top: env(safe-area-inset-top, 0px)` and `--safe-bottom: env(safe-area-inset-bottom, 0px)` on `:root`; set `:root[data-mixin-mobile="true"] { --safe-top: 0px; }` (iOS/Android only — not Desktop) and `:root[data-mixin-platform="android"] { --safe-bottom: 0px; }` (matching specificity) from a synchronous inline `<head>` script before first paint — guard `prompt("MixinContext.getContext()")` / `JSON.parse` with `try/catch` and infer platform from the bridge object when missing. Reference `var(--safe-bottom)` on all bottom bars/sheets so iOS and standard mobile browsers keep their home indicator inset. Avoid unguarded raw `env(safe-area-inset-left/right)` on Android if supporting foldables/tablets. `webview.md` § Immersive layout, safe areas, and native capsule geometry.

## 23. `theme-color` ignored, inverted, or native chrome stuck after Dark/Light toggle

**Symptom:** toggling in-app Light/Dark leaves Mixin's native status bar and top-right capsule stuck on the old color, native chrome falls back to default colors regardless of your CSS theme token, or mid-tone colors show white icons on Android while iOS/Desktop show dark icons.
**Cause:** five traps: (1) Android (`setStatusBarColor` → `color.toColorInt()`) and iOS (`reloadTheme` → `UIColor(hexString:)`) accept **hex `#RRGGBB` only** — CSS Color 4 strings like `oklch()`, `rgb()`, or `hsl()` are rejected; (2) Android's `themeColorScript` reads the **first** `<meta name="theme-color">` while iOS's `Script.getThemeColor` reads the **last**, so duplicate tags disagree across platforms; (3) updating `<meta name="theme-color">` alone does not repaint mobile native chrome; (4) **`media="(prefers-color-scheme: ...)"` is ignored by both iOS and Android** (only Desktop evaluates `media`), so dual `media`-scoped tags break mobile; (5) **luminance thresholds diverge** — Android uses WCAG linear `ColorUtils.calculateLuminance < 0.5` (~`#BCBCBC`), iOS uses gamma `w3cLightness < 0.5` (~`#808080`), and Desktop uses `computeLuminance() < 0.179` (~`#767676`), so mid-tone colors in linear luminance `0.179–0.50` (~`#767676`–`#BCBCBC`) invert chrome polarity on Android.
**Fix:** keep exactly one `<meta name="theme-color">` tag in `<head>` with **no `media` attribute**, always write clearly light or clearly dark `#RRGGBB` hex (avoid `0.179–0.50` linear luminance), and call `window.MixinContext.reloadTheme()` (Android/Desktop) / `window.webkit.messageHandlers.reloadTheme.postMessage("")` (iOS) in `try/catch` whenever `content` changes. Also re-sync from stored preference on full-page morphs (e.g., Turbo `morph` on locale switch) so SSR defaults don't clobber the user's theme. `webview.md` § Theme.

## 24. 401 / `request_id_mismatch` on hand-rolled JWTs (5-minute expiry & `jti == X-Request-Id`)

**Symptom:** previously working raw HTTP/WebSocket signing starts returning `401 Unauthorized` or `request_id_mismatch` (especially after upgrading SDKs or running with a drifted host clock).
**Cause:** three tightened JWT checks (synced across Go v4, Node `7.7.2`, Ruby `4.0.0`, and mobile clients as of Dec 2026): (1) max token lifetime is now **5 minutes** (`exp - iat ≤ 300s`; older examples signed 30-min tokens); (2) **`X-Request-Id` must match the JWT `jti` claim** on every request; (3) client clock-skew tolerance narrowed (Android `2e774a42` lowered the warning threshold from 5 min to **1 min**).
**Fix:** mint a fresh JWT per request with `exp = iat + 300`, generate one UUID and send it in both `jti` and the `X-Request-Id` header (see `scripts/probe.mjs` and `assets/scaffold-bot-echo/node/blaze-client.mjs`), and keep host clocks NTP-synced. `identity-and-keys.md` § Request auth.

## 25. Node Blaze `msg.data` is `undefined` (server & SDKs dropped `data` for `data_base64`)

**Symptom:** a bot handler reading `msg.data` or passing `{ parse: true }` to `BlazeKeystoreClient` suddenly receives `undefined` / fails to parse messages after a server or SDK upgrade.
**Cause:** as of Dec 2026, Mixin sends message payloads **exclusively** as unpadded base64url in `data_base64` — there is no `data` field on the wire. Node SDK `7.7.2` removed `MessageView.data`, `TransferData`, and `BlazeOptions.parse`; iOS (`f9aad58e`), Android (`91049881`, `ce7e9cc5`), Desktop (`b64be960`), and Dart SDK `3.0.0` (`b8c837ff`) all migrated. (Ruby `mixin_bot` `4.0.0` `base_message_params` still wrote `data:` on outbound sends — fixed post-`4.0.0` on `main` `f96fbef8` to `data_base64:`.)
**Fix:** read `msg.data_base64` directly, decode accepting both unpadded base64url (`-`/`_`) and standard padded base64, then `JSON.parse` for JSON categories (`APP_CARD`, `SYSTEM_SAFE_SNAPSHOT`, etc.). `blaze.md` § Wire protocol.

## 26. WebView `alert()`/`confirm()`/`prompt()`, `window.open()`, and Android file uploads/downloads silently break

**Symptom:** confirmation dialogs never appear or immediately cancel on iOS; `window.open()` / `target="_blank"` wipes SPA state on iOS; `<input type="file" accept=".pdf,.csv">` only opens the photo/video picker on Android; `<a download>` on `blob:` URLs does nothing on mobile.
**Cause:** iOS `WKUIDelegate` implements only `MixinContext.getContext()` in `runJavaScriptTextInputPanelWithPrompt` (returning `""` for everything else), omits `alert`/`confirm` delegates, and loads `createWebViewWith` into the same `WKWebView` returning `nil`; Android `onShowFileChooser` always launches `ActivityResultContracts.PickVisualMedia` (single image/video only, or camera when `capture` is set) and `setDownloadListener` sends URLs to `ACTION_VIEW` (dropping `blob:`); iOS has no `WKDownloadDelegate`.
**Fix:** use in-page modals/sheets instead of native JS dialogs; use `openInBrowser(url)` for external pages and signed HTTPS downloads (or deliver files via bot chat messages); accept non-media document uploads via Mixin chat (`PLAIN_DATA`) or an external upload page opened via `openInBrowser`. `webview.md` § WebView engine quirks, lifecycle & platform constraints.
