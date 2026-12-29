# Webview — bot as an app

A Mixin bot is two surfaces: the **chat** (Blaze messages → messaging.md) and an embedded **webview** the client opens over your web app. The page runs in Messenger's in-app browser, gets a context object, and can call a small native bridge. All bridge and runtime facts below are verified against Node SDK `7.7.2` (`src/webview/{client,type}.ts`) and the three Messenger clients (`2026-12-28/29`); design rules are distilled from the official design docs and client implementations.

## Handoff into the webview

Users open the bot homepage via (docs: app/design/user-interaction.md): the **bot icon at the chat bottom**, the **lower-left chat menu** (group/shared bots), or the **bot profile popup**. That loads the dashboard-configured **Home URL**.

Programmatic handoff from chat: send an **APP_CARD** (Go `BlazeClient.SendAppCard(convId, recipientId, title, description, action, iconUrl)`; Node `message.sendAppCard`) whose `action` is your page URL, e.g. `https://your-app.example/dashboard`. Messenger opens it in the webview on tap. `APP_BUTTON_GROUP` buttons also support the command form `action: "input:subscribe"` — tapping auto-sends that text to the bot (docs: app/design/user-interaction.md).

### Resource Patterns whitelist (exact matching rules)

Dashboard **Resource Patterns** ("a whitelist used to prevent fake bot links", docs: app/getting-started/create-app.md) are checked verbatim on all three clients with subtle trailing-slash differences:

- **Match rule:** case-insensitive `scheme` + case-insensitive `host` + `url.path.startsWith(rule.path)` (iOS `App+URLValidation.swift`, Android `StringExtension.kt` `matchResourcePattern`, Desktop `app.dart` `matchesResource`).
  - **iOS only** lets an empty URL path (`""`) match rule path `"/"`. **Android and Desktop** do raw `startsWith`: registering `https://app.example/` (with trailing slash) does **not** match bare `https://app.example` (path `""`).
  - Prefix matching has no segment boundary: `https://app.example/app` also matches `/app-other`.
  - **Best practice:** register the bare origin `https://app.example` when owning the whole host; for subpaths, register `https://app.example/subpath/` with a trailing slash and always link under `/subpath/`.
- **Three concrete impacts of a missing or mismatched Resource Pattern:**
  1. Opening via `APP_CARD` / `APP_BUTTON_GROUP` hits the Suspicious Link interstitial (`SuspiciousLinkView`); on iOS, tapping Continue strips `context.appEnvironment` and `context.isImmersive` (`MixinWebViewController.swift:585-597`).
  2. Native `•••` Share/Forward degrades from a rich `APP_CARD` to a plain-text URL on all three clients.
  3. `signBotSignature` fails and returns empty (`[]` / `'[]'`).

### Observing `conversation_id`

Read `getMixinContext().conversation_id` (and `platform`) inside the page to key per-chat state or target follow-up messages. When a bot is opened outside a chat, iOS and Android default `conversation_id` to the 1-on-1 bot DM conversation id.

> **Do not rely on `Mixin-Conversation-ID` server-side:** Android attaches the HTTP header `Mixin-Conversation-ID` (`WebFragment.kt:1081`, `2007`), but **iOS and Desktop do not send it**. Always read `conversation_id` client-side from `MixinContext`.

## JS bridge — `WebViewApi()` vs raw native bridges

`@mixin.dev/mixin-node-sdk` `7.7.2` `WebViewApi()` wraps **7** methods (`getMixinContext`, `reloadTheme`, `playlist`, `close`, `getAssets`, `getTipAddress`, `tipSign`). Four additional bridge methods (`openInBrowser`, `showToast`, `verifyPin`, `signBotSignature`) are **not** in `WebViewApi()` — call those directly on `window.webkit.messageHandlers.*` (iOS) or `window.MixinContext.*` (Android/Desktop) with platform guards.

| Call | In `WebViewApi()`? | iOS | Android | Desktop | Purpose |
|---|---|---|---|---|---|
| `getMixinContext()` | ✅ | ✅ | ✅ | ✅ | Client + chat context |
| `reloadTheme()` | ✅ | ✅ | ✅ | ✅ | Re-extract `theme-color` after dynamic change (Desktop also observes `<head>` mutations & `prefers-color-scheme`) |
| `playlist(urls)` | ✅ | ✅ | ✅ | ❌ (no-op stub) | Play audio playlist natively |
| `close()` | ✅ | ✅ | ✅ | ✅ | Close webview → back to chat |
| `getAssets([asset_ids], cb)` | ✅ | ✅ gated (lowercase UUIDs!) | ✅ gated | ❌ (stub → `'[]'`) | User balances — gating below |
| `getTipAddress(chainId, cb)` | ✅ | ❌ **rejects, `''`** | ✅ TIP sheet | ❌ (stub → `''`) | Chain-scoped address proof |
| `tipSign(chainId, msg, cb)` | ✅ | ❌ **rejects, `''`** | ✅ TIP sheet, secp256k1 hex | ❌ (stub → `''`) | User TIP-signs a message |
| `openInBrowser(url)` | ❌ raw | ✅ `SFSafariViewController` (`void`) | ✅ external browser (`boolean`) | ✅ system browser (always `true`) | Open an http(s) URL outside the bot view |
| `showToast(text)` | ❌ raw | ❌ | ✅ | ❌ (no-op stub) | Android-only native toast |
| `verifyPin(cb)` | ❌ raw | ❌ | ✅ **verified bots only** | ❌ (stub → `false`) | Android-only PIN prompt bridge |
| `signBotSignature` | ❌ raw | ✅ verified (`[]` array on deny) | ✅ verified (`'[]'` string on deny) | ✅ verified (`'[]'` string on deny) | Route-API signing for the verified app itself (Resource Pattern match) |

Verified per client: ios-app `v7.3.0` (`WebViewMessageHandler.swift` — TIP calls hard-coded to return empty strings; `openInBrowser` returns `void` and presents an in-app `SFSafariViewController` sheet keeping the bot alive underneath), android-app `v7.3.1` (`WebFragment.kt` `WebAppInterface` — `openInBrowser` validates http(s) and returns `boolean`; `verifyPin` checks `isVerifiedBot` at `:1288` and immediately calls `cb(false)` for unverified bots), flutter-app `v7.1.6+637` (`lib/utils/web_view/desktop/bot_window.dart` — `openInBrowser` always returns `true` and validates http(s) asynchronously before calling `launchUrl`; non-hanging stubs for unsupported methods so pages never wait).

**Per-method & SDK caveats:**

- **`signBotSignature` payload/reply mismatch:** iOS expects a 6-element mixed array `[appId, reloadPublicKey: boolean, method, path, body, callback]` and invokes `callback([])` (empty JS **Array**) on denial; Android expects `Array<String>` (`reloadPublicKey.toBoolean()`) and invokes `callback('[]')` (**String**); Desktop accepts bool or string and invokes `callback('[]')`. On iOS (`17237411`), verified apps plus an internal debug whitelist (`DiagnoseSwitches.botSigningWhitelist`) are allowed; on Desktop (`992b922d`), replies are target-origin-scoped and correlated by request id.
- **`getAssets(ids, cb)` lowercase UUIDs:** iOS requires **lowercase** UUIDs (`UUID.isValidLowercasedUUIDString`, `MixinWebViewController.swift:743`) — uppercase UUIDs fail silently with `'[]'`. Passing an empty array `[]` returns the **full token list** on both iOS (`TokenDAO.appTokens`) and Android (`tokenEntry()`).
- **`WebViewApi()` limitations (`src/webview/client.ts` 7.7.2):**
  - `WebViewApi().getMixinContext()` does **not** wrap `prompt(...)` or `JSON.parse(...)` in `try/catch` (and omits `platform` if iOS returns `""`). Use the guarded inline `<head>` boot script below instead of calling `WebViewApi()` at boot.
  - `getTipAddress` and `tipSign` reuse fixed singleton globals (`window.tipAddressCallbackFunction` / `window.tipSignCallbackFunction`) without cleanup — never fire concurrent calls.
- iOS and Android also register `_mw_` (web3 wallet bridge, main-frame http/https origins only; Solana V1 tx support on iOS `0ccfafc6`). Third-party bot pages normally use neither `_mw_` nor `signBotSignature`; know they exist when auditing webview behavior.

```ts
interface Context {
  app_version?: string;
  immersive?: boolean;
  appearance?: 'light' | 'dark';
  currency?: string;
  locale?: string;
  platform?: 'iOS' | 'Android' | 'Desktop';
  conversation_id?: string;
}
interface WebviewAsset { asset_id, balance, chain_id, icon_url, name, symbol: string }
```

(node: `dist/index.d.ts` 7.7.2)

### Bridge plumbing

- **iOS (WebKit):** native handlers at `window.webkit.messageHandlers.{MixinContext,reloadTheme,playlist,close,getAssets,getTipAddress,tipSign,openInBrowser,signBotSignature,_mw_}`; `getMixinContext` calls `prompt('MixinContext.getContext()')` returning a JSON string (`{app_version, immersive, appearance, currency, locale, platform, conversation_id}`), defaulting `platform` to `'iOS'`. UA carries `Mixin/<app-version>` (`applicationNameForUserAgent`).
- **Android:** JS interface object `window.MixinContext` (`.getContext()`, `.reloadTheme()`, `.playlist(audios)`, `.close()`, `.getAssets(ids, cb)`, `.getTipAddress`, `.tipSign`, `.openInBrowser`, `.showToast`, `.verifyPin`, `.signBotSignature`), defaulting `platform` to `'Android'`. UA appends `Mixin/<version> GOOGLE_PAY_SUPPORTED`.
- **Desktop (Flutter `v7.1.6+637`):** native mobile-style bot window composer (`••• | ✕` capsule, title row or immersive drag strip; **`immersive` supported**) injecting an Android-shaped `window.MixinContext` (`platform: 'Desktop'`; UA carries `Mixin/<version>`). Unsupported methods immediately answer callbacks with `''` / `false` / `'[]'`.
- **Callback-name validation (Android & Desktop):** both Android (`JavaScriptCallback.kt`, `a28fbb94`) and Desktop (`bot_window.dart`) validate callback names against `^[A-Za-z_$][A-Za-z0-9_$]*(\.[A-Za-z_$][A-Za-z0-9_$]*)*$`, and Android quotes string arguments via `JSONObject.quote`. Always pass plain identifier or dotted global function names — never JS expressions.
- **Outside Messenger** (plain browser) both bridges are absent: `getMixinContext()` returns `{}` and `platform` is `undefined` — guard every call, e.g. `if (!ctx.platform) /* web fallback */`.

Use `WebViewApi()` for the 7 methods it wraps (after the boot guard), and wrap the 4 raw methods behind a small helper rather than scattering `window.webkit` checks across UI code.

### Theme

- **Single `<meta name="theme-color">` with `#RRGGBB` hex and NO `media` attribute** (docs: app/design/color.md):
  - **Hex-only `#RRGGBB`:** Android (`WebFragment.kt` `setStatusBarColor` → `color.toColorInt()`) and iOS (`MixinWebViewController.swift` `reloadTheme` → `UIColor(hexString:)`) reject CSS Color 4 strings (`oklch()`, `rgb()`, `hsl()`) and silently fall back to default chrome colors. Desktop normalizes CSS colors via computed style (ignoring transparent) — **always write `#RRGGBB` hex** for all three.
  - **One tag, placed in `<head>`, mutated in place:** Android's `themeColorScript` and Desktop read forward (`i = 0..n-1`, first match wins) while iOS's `Script.getThemeColor` scans backward (`i = n-1..0`, last match wins). Desktop's `MutationObserver` watches `<head>` only.
  - **`media` attribute trap:** Desktop (`bot_window.dart` `_themeColorScript`) evaluates `media="(prefers-color-scheme: ...)"`, but **iOS and Android ignore `media` completely**. Dual `<meta name="theme-color" media="...">` tags make Android always pick the first tag and iOS always pick the last. Keep exactly one tag without `media` and mutate its `content` via JS.
- **3-client luminance threshold mismatch (avoid mid-tone `theme-color`s!):**

| Client | Formula | Dark threshold | Approx. sRGB gray crossover |
|---|---|---|---|
| iOS (`UIColorExtension.swift`) | `w3cLightness` (`0.299R + 0.587G + 0.114B`, gamma sRGB) | `< 0.5` | `~#808080` |
| Android (`ViewExtension.kt`) | `ColorUtils.calculateLuminance` (WCAG linear sRGB) | `< 0.5` | **`~#BCBCBC`** |
| Desktop (`bot_window.dart`) | `color.computeLuminance()` (WCAG linear sRGB) | `< 0.179` | `~#767676` |

  Avoid mid-tone `theme-color` values in linear luminance `0.179–0.50` (~`#767676`–`#BCBCBC`, including many pastel/brand blues and greens): Android flips status-bar and capsule chrome to dark mode (white icons) while iOS and Desktop stay light mode. Use clearly light hexes (`#FFFFFF`, `#F5F6FA`) for light mode and clearly dark hexes (`#0F1115`, `#1C1E22`) for dark mode.
- **Appearance source:** on iOS and Android, `ctx.appearance` (`'light' | 'dark'`) reflects Mixin Messenger's **in-app** theme (which can differ from OS `prefers-color-scheme`). On Desktop, `appearance` is read from `prefers-color-scheme` (synced via `setBrightness` on macOS/Windows; GTK theme on Linux), and Desktop caches the last `theme-color` per `appId`/origin in memory. React to `ctx.appearance` first and fall back to `prefers-color-scheme`.
- **Call `reloadTheme()` on dynamic theme changes:** mutating `<meta name="theme-color">` alone does not repaint mobile native chrome. Invoke `window.MixinContext.reloadTheme()` (Android/Desktop) or `window.webkit.messageHandlers.reloadTheme.postMessage("")` (iOS), wrapped in `try/catch`, only when `content` actually changed (docs: app/design/dark-mode.md).
- **Re-sync across full-page morphs:** frameworks that morph `<body>` and replace `<head>` meta tags on navigation or locale switch (e.g., Turbo `morph`) can revert `<meta name="theme-color">` and theme attributes to SSR defaults without re-running mount hooks. Re-apply from stored preference on morph/load events.
- For full-screen layouts enable **Immersive mode** in the dashboard (Information → Immersive checkbox): you control everything except the status bar; `ctx.immersive` reflects it in-page (docs: app/design/immersive-mode.md).

### Immersive layout, safe areas, and native capsule geometry

Android and iOS handle insets **asymmetrically** — applying raw `env(safe-area-inset-top)` breaks both, and applying raw `env(safe-area-inset-bottom)` double-pads Android while being **required** on iOS:

- **Android double-pads both top AND bottom (`WebActivity.kt` → `SystemUIManager.setSafeContainerPadding`, plus `WebFragment.kt` `applySafeTopPadding`):** `WebActivity` pads `binding.container` natively by `statusBars().top` **and** `navigationBars().bottom` and returns `WindowInsetsCompat` **unconsumed**. With `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, Chromium WebView still exposes both `env(safe-area-inset-top)` (~44–50 px) and `env(safe-area-inset-bottom)` (~16–24 px), creating blank bands above the web navbar and below the bottom tab bar / fixed composer bar. On **phone landscape**, `SystemUIManager` consumes left/right insets (`insets.inset`), whereas on **unfolded foldables/tablets** left/right status/nav/cutout insets are left unconsumed (`fe4b6a02`, `1be6dc16`) — avoid unguarded raw `env(safe-area-inset-left/right)` on Android if supporting foldables/tablets.
- **iOS clears top only (`WebView.xib`):** `webViewWrapperView.top` is pinned below `statusBarBackgroundView` (`safeArea.top` in immersive mode; `titleWrapperView.bottom` otherwise), while `webViewWrapperView.bottom` is pinned to `superview.bottom` (`contentInsetAdjustmentBehavior = .never`). Zero `--safe-top` on iOS mobile, **keep `env(safe-area-inset-bottom)` on iOS** for the home indicator.

Recommended synchronous `<head>` boot script + CSS pattern:

```html
<script>
  (function () {
    var root = document.documentElement;
    var defaultPlatform = null;
    var raw = "{}";
    try {
      if (window.webkit && window.webkit.messageHandlers && window.webkit.messageHandlers.MixinContext) {
        defaultPlatform = "iOS";
        raw = prompt("MixinContext.getContext()") || "{}";
      } else if (window.MixinContext && typeof window.MixinContext.getContext === "function") {
        defaultPlatform = "Android";
        raw = window.MixinContext.getContext() || "{}";
      }
    } catch (e) {}
    var ctx = {};
    try { ctx = JSON.parse(raw) || {}; } catch (e) {}
    var platform = ctx.platform || defaultPlatform;
    var appearance = ctx.appearance;
    if (appearance !== "light" && appearance !== "dark") {
      appearance = window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";
    }
    root.dataset.mixinAppearance = appearance;
    if (ctx.immersive) root.dataset.mixinImmersive = "true";
    // Keep data-mixin-mobile limited to iOS/Android — NOT Desktop.
    if (platform === "iOS" || platform === "Android") root.dataset.mixinMobile = "true";
    if (platform) root.dataset.mixinPlatform = String(platform).toLowerCase();
  })();
</script>
```

```css
:root {
  --safe-top: env(safe-area-inset-top, 0px);
  --safe-bottom: env(safe-area-inset-bottom, 0px);
}
:root[data-mixin-mobile="true"] { --safe-top: 0px; }
:root[data-mixin-platform="android"] { --safe-bottom: 0px; }
```

- Run the detection **synchronously in `<head>`** before first paint (not after JS framework hydration) to prevent layout jumps and light/dark FOUC. Always guard `prompt("MixinContext.getContext()")` / `JSON.parse` with `try/catch` and `"{}"` fallback — iOS can return `null` or `""`.
- Infer `platform` (`'iOS'` / `'Android'`) from the bridge object when `ctx.platform` is omitted (so malformed or throwing context calls on mobile still set `mixinMobile` / `mixinPlatform` and zero the right insets). Match selector specificity (`:root[data-mixin-mobile="true"]`, `:root[data-mixin-platform="android"]`) so the overrides beat theme `:root:is(...)` token blocks.
- Reference `var(--safe-bottom)` (not raw `env(safe-area-inset-bottom)`) on bottom tab bars, floating action buttons, bottom-anchored composer bars, `<main>` bottom padding, and bottom-sheet modal footers — that zeroes the duplicate gap on Android Mixin while preserving the home indicator inset on iOS Mixin and standard mobile browsers.

#### Native floating capsule (`••• | ×`) geometry

Verified directly against all three client layouts:

| Client | Control & size | Offset from top/end | Vertical pill center | Native chrome |
|---|---|---|---|---|
| Android (`fragment_web.xml`) | `web_control` `88dp × 32dp` | `marginTop: 6dp`, `marginEnd: 6dp` | `22dp` | Non-immersive `title_ll` `44dp` (`icon_iv` `30dp`, `title_tv` `marginEnd: 100dp`) |
| iOS (`WebView.xib`, `PageControlView.xib`) | `pageControlView` `88pt × 40pt` (visual pill `32pt` inside) | `top: 0pt`, `trailing: 10pt` | `20pt` | Non-immersive `titleWrapperView` `44pt` |
| Desktop (`BotWindowComposer.{swift,cpp,cc}`, `bot_window.dart`) | Capsule `88 × 32` | Immersive: `top: 6px` below drag strip, `right: 6px` | `22px` | Default & min window **`380 × 750`** (resizable larger). Immersive: **`28px`** native drag strip *above* webview (colored by `theme-color`). Non-immersive: **`48px`** title row (`24×24` icon at `left: 12px` turning into `‹` back button when `canGoBack`, `16px` title, capsule at `top: 8px, right: 6px`). |

Layout rules that keep Android, iOS, and Desktop pixel-aligned:

1. **Flat full-width sticky topbar (`44px` tall across iOS, Android, AND Desktop immersive)** — aligns cleanly with Android (`22dp`), iOS (`20pt`), and Desktop (`22px`) capsule centers. Never float a rounded pill navbar behind Mixin's native capsule (double-pill collision).
2. **Reserve `padding-inline-end: 104px`** (`88 + 6..10 + 6..10`) on immersive topbars across all three platforms so right-edge actions never slide beneath the capsule.
3. **Match immersive control heights** (`30px` brand mark, `32px` CTA/avatar pills) to align visually with Mixin's `32px` capsule.
4. **Don't mirror `•••`:** avoid placing a three-dot menu icon beside Mixin's native `••• | ×` capsule (use a distinct hamburger `☰` or settings icon). Budget horizontal space for `360px` Android, `375px` iOS, and `380px` Desktop min widths (`360 - 12 - 104 = 244px` usable).

#### Popovers, dialogs, and soft keyboards

- **Popover UA defaults:** native `[popover]` styles (`inset: 0; margin: auto`) can fight JS positioning in Android/iOS WebViews. Set `inset: auto; max-height: min(75dvh, 32rem); overflow-y: auto;` on positioned menus, and keep z-index above sticky headers for non-top-layer fallbacks.
- **Viewport clamping & capsule clearance:** clamp popover coordinates against `window.visualViewport?.width` / `height` (falling back to `documentElement.clientWidth` / `clientHeight`) so soft keyboards don't push menus off-screen, and enforce a `>= 50px` top gutter when `immersive === true` so flipped menus never cover the `44px` native capsule.
- **Tall mobile bottom sheets:** cap **both** `<dialog>` and its inner flex `.dialog-panel` at `max-h-[calc(100dvh-4.5rem)]` with `flex flex-col overflow-hidden` on the panel and `flex-1 min-h-0 overflow-y-auto` on the scroll body. Setting `max-h` only on `<dialog>` (which has `overflow: hidden`) clips the submit button on short viewports instead of scrolling.
- **Fixed bottom bars:** any mobile fixed composer/toolbar needs matching bottom padding on `<main>` or the page container (`calc(<bar-height> + var(--safe-bottom))`) so it doesn't obscure the final row or pagination.

## WebView engine quirks, lifecycle & platform constraints

Verified across `MixinWebViewController.swift`, `WebViewController.swift`, `WebFragment.kt`, `bot_window.dart`, `web_view_desktop.dart`, and the Desktop native composers:

- **Typography & auto-linking:**
  - iOS enforces `minimumFontSize = 12` (`MixinWebViewController.swift:40`) — never build tight badges/layouts assuming `< 12px` text will render smaller.
  - iOS sets `dataDetectorTypes = .all` (`:38`), turning dates, addresses, emails, and long numbers/IDs into blue clickable links. Always add `<meta name="format-detection" content="telephone=no, date=no, address=no, email=no">`.
  - Android locks `textZoom = 100` (`WebFragment.kt:586`), ignoring OS font-scale settings inside the WebView.
- **Native JS dialogs & popups:**
  - iOS `WKUIDelegate` omits `alert`/`confirm` delegates (they silently do nothing / return `false`) and hijacks `window.prompt()` (anything other than `MixinContext.getContext()` immediately returns `""`).
  - `window.open()` / `target="_blank"` navigates the **same** WebView on iOS (`createWebViewWith` returns `nil`), and Android does not enable multi-window popups.
  - Always build in-page modals/sheets instead of native JS dialogs, and open external pages with `openInBrowser(url)`.
- **File uploads & downloads:**
  - Android `onShowFileChooser` (`WebFragment.kt:807-889`) always launches `ActivityResultContracts.PickVisualMedia` (single image/video only, or camera when `capture` is set). `<input type="file" accept=".pdf,.csv,.json">` and `multiple` **cannot pick documents or multiple files on Android**. Accept documents via Mixin chat (`PLAIN_DATA`) or an external browser page opened via `openInBrowser(url)`.
  - Mobile `blob:` / `<a download>` fails (`ACTION_VIEW` on Android drops `blob:`; iOS implements no `WKDownloadDelegate`). Serve downloads via signed HTTPS URLs opened with `openInBrowser(url)`, or send files back to the chat as bot messages.
- **Media, permissions & WebAuthn/Payments:**
  - iOS enables `allowsInlineMediaPlayback = true` (put `playsinline` on `<video>`) with user gesture required for video only.
  - Android enables autoplay (`mediaPlaybackRequiresUserGesture = false`) and fullscreen video (`onShowCustomView` forces landscape and hides the capsule), grants only camera/mic/geolocation (`onPermissionRequest` denies other resources such as MIDI/DRM), and enables WebAuthn Passkeys (`WEB_AUTHENTICATION_SUPPORT_FOR_APP`) + `PAYMENT_REQUEST` (`GOOGLE_PAY_SUPPORTED` UA).
- **Back navigation & gestures:**
  - iOS enables `allowsBackForwardNavigationGestures = true` and `interactivePopOut = true` — keep custom horizontal swipes/carousels off the left edge (`x < 20px`).
  - Android system Back calls `webView.goBack()` before exiting.
  - **Desktop immersive mode has NO visible back button** (only `⌘[` / `⌘]` on macOS, `Alt+←` / `Alt+→` on Windows/Linux, and mouse buttons 4/5). Always render an explicit in-page back button on sub-routes in immersive mode using standard History API (`pushState`).
- **Caching, storage & floating-window lifecycle:**
  - Android calls `webView.clearCache(true)` on **every `onPageStarted`** (`WebFragment.kt:1904`) and on manual Refresh — serve lightweight bundles via fast CDN; do not depend on Android WebView HTTP disk caching.
  - Android executes `javascript:localStorage.clear()` when the user revokes app authorization (`WebFragment.kt:1690`) — treat `localStorage` as volatile cache, not source of truth.
  - Floating clips (up to 6 on mobile): iOS keeps message handlers alive while minimized; **Android removes `window.MixinContext` in `generateWebClip`** (`:1391`) and re-attaches it on restore — guard background timers and WebSocket callbacks against `window.MixinContext` being temporarily absent.
  - Desktop deduplicates open windows by `${appId}|${conversationId}|${url}` (`web_view_desktop.dart:52`); Windows WebView2 shares `web_view_user_data`.
- **Deep links & native `•••` menu / sharing:**
  - Both Android and Desktop apply a 1-second duplicate throttle on `mixin://` navigations.
  - Desktop brings the main window to front and prompts for confirmation on `mixin://send`, `conversations?start=`, and non-http(s) schemes (`9df3b582`); WalletConnect (`wc:`) links are dropped on Desktop (`bot_window.dart:435`).
  - Android strips `intent:` `component`, `selector`, and `flags` (`ExternalWebIntent.kt`, `573c5bce`) and closes the WebView on main-frame external app launch.
  - iOS auto-cancels in-flight `mixin://codes/` OAuth authorizations if the webview closes early (`MixinWebViewController.swift:304-317`).
  - Bot `•••` menus expose Share/Forward, Float (mobile), Refresh, About, and View Authorization (mobile) — **not** Copy Link, Open in Browser, or Scan QR (except Desktop's Linux X11 fallback menu). Sharing emits an `APP_CARD` only when the current URL matches Resource Patterns, using `document.title` (keep concise — **≤ 32 chars** for iOS truncation; Desktop puts it in card `description`; honor `shareable: false` for private/account pages).
- **Image long-press QR scan:** iOS injects `img { -webkit-user-select: none; -webkit-touch-callout: none; }` and fetches `elementFromPoint.src` over HTTP(S) via Alamofire — `<canvas>`, `<svg>`, and `data:` QR images won't scan on iOS. Always show an explicit copy or `mixin://` button beside QR codes.
- **Debugging:** iOS 16.4+ Safari Web Inspector (`DiagnoseSwitches.isWebViewInspectable`); Android `chrome://inspect` (`Constants.Debug.WEB_DEBUG`).

## Design conventions (docs: app/design/*)

- **Title bar** (title-bar.md): default bots get a fixed title bar showing the bot icon + name — you don't control it; account for it in layout.
- **Floating menu** (floating-menu.md): a fixed capsule in the **upper-right** with share / floating window / about / refresh is always rendered. Reserve that corner — never put interactive elements where it occludes them (double rule in immersive mode).
- **Consistency & hierarchy** (overview.md): consistent fonts/colors/buttons across pages; one clear highlight per page; follow platform (iOS/Android) conventions.
- **Minimize input** (overview.md): prefer pickers and authorization (OAuth, phone scope) over typing; pre-fill what context gives you (`currency`, `locale`).
- **Perceived performance** (overview.md): avoid long waits; when unavoidable show loading animation, progress bar + cancel button.
- **Notifications** (overview.md): only push important events; let users opt into push types or they will mute/block the bot.
- **Buttons** (color.md): use the provided 24-color palette (e.g. `0x7983C2, 0x8F7AC5, 0xC5595A, 0xC97B46, 0x76A048, 0x3D98D0, …` full list in the doc) — tuned for both light and dark modes.
- **Stickers** (sticker.md): sticker *albums* are artist submissions (9–30 WebP/Lottie stickers, 256–512 px each, `manifest.json` + `banner.png` + `thumb.webp`, zip with copyright notice sent to Mixin Messenger 1039549) — not a webview feature; bots only *consume* stickers as `PLAIN_STICKER` messages. Don't over-invest here for app bots.
- **Chat-side patterns** (user-interaction.md): on first "Hello" reply with an intro + APP_BUTTON opening the homepage; keyword auto-replies for common questions, escalate the rest to customer service; push short updates as text, long ones as POST articles (markdown → send to bot 7000103014 to convert); `input:`-action buttons for one-tap commands.

## Auth inside the webview

`getMixinContext()` is **context, not authentication**: `conversation_id` identifies the chat and `platform` the client, but any page can read it. Escalate per need:

- **Full identity**: run the OAuth flow from inside the webview (→ identity-and-keys.md) — authorize URL with your `client_id`/`scope`, PKCE exchange; store per-user server-side.
- **Balance proofs**: `getAssets(ids, cb)` returns the user's balances for chosen assets — gated on mobile (`MixinWebViewController.reportAssetsIfVerified` ios-app, `WebFragment.getAssets` android-app): (1) every id must be a uuid — **lowercase on iOS** (`UUID.isValidLowercasedUUIDString`), and an **empty list returns the full token list** on both iOS and Android; (2) the **current page's host must equal the app's Home URL host** — calling it from another whitelisted page fails with `'[]'`; (3) the app must be **verified** or the user must have granted it `ASSETS:READ` via OAuth (`GET /authorizations?app=` is consulted live). Desktop stubs it to immediately return `'[]'`.
- **Action proofs**: `getTipAddress` / `tipSign` work **only on Android** (TIP authorization sheet; signature is secp256k1 hex). iOS `v7.3.0` always rejects with empty strings; Desktop stubs both to immediately return `''`. Never make them the only path — wrap with OAuth + server-side TIP flows for iOS/Desktop users. `verifyPin` is Android-only **and** verified-bot-only. `signBotSignature` works on **all three platforms** for verified bots (with Resource Pattern match; beware `[]` array vs `'[]'` string on denial).

## Verify it worked

- **Open on all three platforms**: `getMixinContext().platform` reports `iOS` / `Android` / `Desktop` respectively; in a plain browser it returns `{}` and the fallback renders.
- **Handoff + Resource Patterns**: from chat, tap your `APP_CARD` → opens directly in webview with no Suspicious Link warning, `conversation_id` matches the chat, native `•••` Share emits an `APP_CARD` (with concise `document.title` ≤ 32 chars), and bare-origin vs trailing-slash links match on Android/Desktop as well as iOS.
- **Safe areas, immersive header & Desktop `380×750`**: with `viewport-fit=cover`, confirm zero extra top gap on iOS/Android (`--safe-top: 0px`), zero extra bottom gap on Android (`--safe-bottom: 0px`), preserved home indicator inset on iOS, `44px` flat topbar centered against the native `••• | ×` capsule with `104px` right clearance across Android (`360px`), iOS (`375px`), and Desktop (`380×750` min window, `28px` drag strip above webview), plus a working in-page back button on immersive sub-routes.
- **Theme**: single `<meta name="theme-color">` in `<head>` with **no `media` attribute**, `#RRGGBB` hex outside the `0.179–0.50` linear-luminance band (`~#767676`–`#BCBCBC`), `data-mixin-appearance` applied synchronously before first paint, `reloadTheme()` repaints native chrome on toggle, and morphs/locale switches preserve the theme.
- **Engine hygiene & dialogs**: `<meta name="format-detection" content="telephone=no, date=no, address=no, email=no">` present; no `window.alert`/`confirm`/`prompt` or `window.open`; popovers clamp inside `visualViewport` below the `50px` immersive top line; tall bottom sheets scroll cleanly inside `calc(100dvh - 4.5rem)`; no critical flow relies on Android document pickers, `blob:` downloads, or persistent `localStorage`.
- **Bridge calls**: `getAssets(['c94ac88f-…'])` (lowercase UUID) returns the XIN balance on mobile (`'[]'` on Desktop); `close()` returns to the chat on all three platforms; `window.MixinContext` absence when minimized on Android doesn't throw.

## Sources

- node: `@mixin.dev/mixin-node-sdk` 7.7.2 — `src/webview/client.ts`, `src/webview/type.ts`, `dist/index.d.ts` (2026-12-29)
- iOS client: `MixinNetwork/ios-app` master @ 2026-12-28 (`49e63e01`, v7.3.0) — `WebViewMessageHandler.swift`, `MixinWebViewController.swift` (`0ccfafc6`, `17237411`), `WebViewController.swift`, `WebView.xib`, `PageControlView.swift`, `PageControlView.xib`, `WebMoreMenuViewController.swift`, `MixinWebContext.swift`, `UIColorExtension.swift`, `App+URLValidation.swift`, `TokenDAO.swift`
- Android client: `MixinNetwork/android-app` master @ 2026-12-29 (`911ff16c`, v7.3.1) — `WebActivity.kt`, `SystemUIManager.kt` (`fe4b6a02`, `1be6dc16`), `WebFragment.kt` (`a28fbb94`, `573c5bce`), `JavaScriptCallback.kt`, `ExternalWebIntent.kt`, `WebControlView.kt`, `FloatingManager.kt`, `fragment_web.xml`, `StringExtension.kt`, `ViewExtension.kt`
- Desktop client: `MixinNetwork/flutter-app` main @ 2026-12-28 (`651b016a`, v7.1.6+637) — `lib/utils/web_view/desktop/bot_window.dart` (`9df3b582`, `992b922d`), `bot_window_popup.dart`, `web_view_desktop.dart`, `forward_web_page.dart`, `lib/db/extension/app.dart`, `macos/Runner/BotWindowComposer.swift`, `windows/runner/bot_window_composer.cpp`, `linux/bot_window_composer.cc`
- docs: app/getting-started/create-app.md (Home URL, Resource Patterns, Immersive)
- docs: app/design/{overview,title-bar,dark-mode,immersive-mode,floating-menu,color,sticker,user-interaction}.md (docs content 2026-08-02)
- go: `bot-api-go-client/v4` v4.1.1 `blaze.go` `SendAppCard`; APP_CARD payload limits → messaging.md
