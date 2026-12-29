# Webview — bot as an app

A Mixin bot is two surfaces: the **chat** (Blaze messages → messaging.md) and an embedded **webview** the client opens over your web app. The page runs in Messenger's in-app browser, gets a context object, and can call a small native bridge. All bridge facts below are verified against Node SDK `7.7.2` `WebViewApi` (`dist/index.d.ts` + `dist/index.js`) and the three Messenger clients (`2026-12-28/29`); design rules are distilled from the official design docs.

## Handoff into the webview

Users open the bot homepage via (docs: app/design/user-interaction.md): the **bot icon at the chat bottom**, the **lower-left chat menu** (group/shared bots), or the **bot profile popup**. That loads the dashboard-configured **Home URL**.

Programmatic handoff from chat: send an **APP_CARD** (Go `BlazeClient.SendAppCard(convId, recipientId, title, description, action, iconUrl)`; Node `message.sendAppCard`) whose `action` is your page URL, e.g. `https://your-app.example/dashboard`. Messenger opens it in the webview on tap.

> **Dashboard whitelist is mandatory**: "Resource Patterns" in the dashboard is "a whitelist used to prevent fake bot links. When opening card and button type messages, it will check whether the linked domain name is in the whitelist. For `APP_CARD` or `APP_BUTTON_GROUP` messages, you need to ensure that the `action` is in the whitelist." (docs: app/getting-started/create-app.md) Without a matching pattern the card/button will not open. `APP_BUTTON_GROUP` buttons also support the command form `action: "input:subscribe"` — tapping auto-sends that text to the bot (docs: app/design/user-interaction.md).

The chat the user came from is observable inside the page: `getMixinContext().conversation_id` (and `platform`) — use it to key per-chat state, send follow-up messages to the right conversation, etc.

## JS bridge — `WebViewApi()`

Import from `@mixin.dev/mixin-node-sdk` (7.7.2):

| Call | iOS | Android | Desktop | Purpose |
|---|---|---|---|---|
| `getMixinContext()` | ✅ | ✅ | ✅ | Client + chat context |
| `reloadTheme()` | ✅ | ✅ | ✅ | Re-extract `theme-color` after dynamic change (Desktop also auto-observes `<head>` mutations & `prefers-color-scheme`) |
| `playlist(urls)` | ✅ | ✅ | ❌ (no-op stub) | Play audio playlist natively |
| `close()` | ✅ | ✅ | ✅ | Close webview → back to chat |
| `getAssets([asset_ids], cb)` | ✅ gated | ✅ gated (empty list ⇒ full token list) | ❌ (stub → `'[]'`) | User balances — gating below |
| `getTipAddress(chainId, cb)` | ❌ **rejects, empty string** | ✅ TIP sheet, derives chain address | ❌ (stub → `''`) | Chain-scoped address proof |
| `tipSign(chainId, msg, cb)` | ❌ **rejects, empty signature** | ✅ TIP sheet, secp256k1 hex signature | ❌ (stub → `''`) | User TIP-signs a message |
| `openInBrowser(url)` | ✅ | ✅ | ✅ (returns `true`) | Open an http(s) URL in an in-app browser sheet / external browser |
| `showToast(text)` | ❌ | ✅ | ❌ (no-op stub) | Android-only native toast |
| `verifyPin(cb)` | ❌ | ✅ | ❌ (stub → `false`) | Android-only PIN prompt bridge |
| `signBotSignature` | ✅ verified | ✅ verified | ✅ verified (`992b922d`) | Route-API signing for the verified app itself (path-prefix Resource Pattern match; replies `'[]'` when denied) |

Verified per client: ios-app `v7.3.0` (`WebViewMessageHandler` — TIP calls hard-coded to return empty), android-app `v7.3.1` (`WebFragment.kt` `WebAppInterface`), flutter-app `v7.1.6+637` (`lib/utils/web_view/desktop/bot_window.dart` — native mobile-style composer added in `9df3b582`, `signBotSignature` added in `992b922d`, non-hanging stubs for unsupported methods so pages never wait).

iOS also registers `_mw_` (web3 wallet bridge, main-frame http/https origins only; Solana V1 tx support added in `0ccfafc6`). On iOS (`17237411`), `signBotSignature` allows verified apps plus an internal debug whitelist (`DiagnoseSwitches.botSigningWhitelist`); on Desktop (`992b922d`), replies are target-origin-scoped and correlated by request id so earlier navigations cannot read them. Third-party pages normally use neither `_mw_` nor `signBotSignature`; know they exist when auditing webview behavior.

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

(node: dist/index.d.ts 7.7.2)

### Bridge plumbing (why the wrapper exists)

- **iOS (WebKit)**: native handlers at `window.webkit.messageHandlers.{MixinContext,reloadTheme,playlist,close,getAssets,getTipAddress,tipSign,openInBrowser,signBotSignature,_mw_}`; `getMixinContext` is implemented via `prompt('MixinContext.getContext()')` returning a JSON string, and defaults `platform` to `'iOS'`. Verified against ios-app `v7.3.0`: the context payload is exactly `{app_version, immersive, appearance, currency, locale, platform, conversation_id}`. The webview UA carries `Mixin/<app-version>` (`applicationNameForUserAgent`).
- **Android**: everything hangs off `window.MixinContext` as a JS interface object: `.getContext()`, `.reloadTheme()`, `.playlist(audios)`, `.close()`, `.getAssets(ids, globalCallbackName)`, `.getTipAddress`, `.tipSign`, `.openInBrowser`, `.showToast`, `.verifyPin`, `.signBotSignature` — `platform` defaults to `'Android'`. External `intent:` URLs from web content have component, selector, and flags stripped (`573c5bce`).
- **Desktop (Flutter `v7.1.6+637`)**: native mobile-style bot window composer (`••• | ✕` capsule, title row or immersive drag strip; **`immersive` is now supported**) injecting an Android-shaped `window.MixinContext` (`getContext`, `reloadTheme`, `close`, `openInBrowser`, `signBotSignature` working; unsupported methods immediately answer callbacks with `''` / `false` / `'[]'`). `platform` reports `'Desktop'`; UA carries `Mixin/<version>`. Webview-initiated `mixin://send` and `conversations?start=` navigations now prompt for user confirmation first (`9df3b582`).
- **Callback-name validation (Android & Desktop)**: both Android (`JavaScriptCallback.kt`, `a28fbb94`) and Desktop (`bot_window.dart`) validate callback names against `^[A-Za-z_$][A-Za-z0-9_$]*(\.[A-Za-z_$][A-Za-z0-9_$]*)*$` and Android quotes arguments via `JSONObject.quote`. Always pass plain identifier or dotted global function names — never JS expressions.
- Callback methods register a throwaway global (`mixinAssetsCallback_<ts>_<rand>` for getAssets; fixed `tipAddressCallbackFunction` / `tipSignCallbackFunction` for TIP) that the native side invokes with a JSON string; the wrapper parses and deletes it.
- **Outside Messenger** (plain browser) both bridges are absent: `getMixinContext()` returns `{}` and `platform` is `undefined` — guard every call, e.g. `const ctx = WebViewApi().getMixinContext(); if (!ctx.platform) /* web fallback */`.

Keep using the SDK wrapper rather than poking `window.webkit` yourself — it already handles the platform switch, JSON parsing, and callback hygiene.

### Theme

- Advertise your theme color with a **hex `#RRGGBB` value**; Messenger colors the status bar / title bar from it: `<meta name="theme-color" content="#673ab8">` (docs: app/design/color.md). No gradients.
  - **Hex-only `#RRGGBB`:** Android (`WebFragment.kt` `setStatusBarColor` → `color.toColorInt()`) and iOS (`MixinWebViewController.swift` `reloadTheme` → `UIColor(hexString:)`) both reject CSS Color 4 strings (`oklch()`, `rgb()`, `hsl()`) and silently fall back to default chrome colors. Desktop (`bot_window.dart`) reads the first `<meta name="theme-color">` matching `media`, normalizes any CSS color via computed style (ignoring transparent), and watches `<head>` via `MutationObserver` — **still always write `#RRGGBB` hex** for Android and iOS.
  - **Keep a single `<meta name="theme-color">` tag:** Android's `themeColorScript` and Desktop read forward (`i = 0..n-1`, first match wins) while iOS's `Script.getThemeColor` scans backward (`i = n-1..0`, last match wins). Duplicate tags cause opposite colors per platform — mutate `content` on the single tag in place.
- Dark mode: the client follows the system appearance automatically; in-page, react to `ctx.appearance` (`'light' | 'dark'`) first and fall back to `prefers-color-scheme`.
- **Call `reloadTheme()` on dynamic theme changes:** mutating `<meta name="theme-color">` alone does not repaint mobile native chrome. Invoke `window.MixinContext.reloadTheme()` (Android/Desktop) or `window.webkit.messageHandlers.reloadTheme.postMessage("")` (iOS), wrapped in `try/catch`, and only when `content` actually changed (docs: app/design/dark-mode.md).
- **Re-sync across full-page morphs:** frameworks that morph `<body>` and replace `<head>` meta tags on navigation or locale switch (e.g., Turbo `morph`) can revert `<meta name="theme-color">` and theme attributes to SSR defaults without re-running mount hooks. Re-apply from stored preference on morph/load events.
- For full-screen layouts enable **Immersive mode** in the dashboard (Information → Immersive checkbox): you control everything except the status bar; `ctx.immersive` reflects it in-page (docs: app/design/immersive-mode.md).

### Immersive layout, safe areas, and native capsule geometry

Android and iOS handle insets **asymmetrically** — applying raw `env(safe-area-inset-top)` breaks both, and applying raw `env(safe-area-inset-bottom)` double-pads Android while being **required** on iOS:

- **Android double-pads both top AND bottom (`WebActivity.kt` → `SystemUIManager.setSafeContainerPadding`, plus `WebFragment.kt` `applySafeTopPadding`):** `WebActivity` calls `SystemUIManager.setSafeContainerPadding(window, binding.container, ...)`, which pads `binding.container` natively by `statusBars().top` **and** `navigationBars().bottom` (plus left/right status/nav/cutout insets on non-compact/foldable/landscape windows, `fe4b6a02` & `1be6dc16`) and returns `WindowInsetsCompat` **unconsumed**. With `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, Chromium WebView still exposes both `env(safe-area-inset-top)` (~44–50 px) and `env(safe-area-inset-bottom)` (~16–24 px), creating an empty band above the web navbar **and** below the bottom tab bar / fixed composer bar.
- **iOS clears top only (`WebView.xib`):** `webViewWrapperView.top` is pinned below `statusBarBackgroundView` (`safeArea.top` in immersive mode; `titleWrapperView.bottom` otherwise), while `webViewWrapperView.bottom` is pinned to `superview.bottom` (`contentInsetAdjustmentBehavior = .never`). Zero `--safe-top` on iOS mobile, **keep `env(safe-area-inset-bottom)` on iOS** for the home indicator.

Recommended boot + CSS pattern:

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
    if (ctx.immersive) root.dataset.mixinImmersive = "true";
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

- Run the detection **synchronously in `<head>`** before first paint (not after JS framework hydration) to prevent a top/bottom layout jump. Always guard `prompt("MixinContext.getContext()")` / `JSON.parse` with `try/catch` and `"{}"` fallback — iOS can return `null` or `""`.
- Infer `platform` (`'iOS'` / `'Android'`) from the bridge object when `ctx.platform` is omitted (so malformed or throwing context calls on mobile still set `mixinMobile` / `mixinPlatform` and zero the right insets). Match selector specificity (`:root[data-mixin-mobile="true"]`, `:root[data-mixin-platform="android"]`) so the overrides beat theme `:root:is(...)` token blocks.
- Reference `var(--safe-bottom)` (not raw `env(safe-area-inset-bottom)`) on bottom tab bars, floating action buttons, bottom-anchored composer bars, `<main>` bottom padding, and bottom-sheet modal footers — that zeroes the duplicate gap on Android Mixin while preserving the home indicator inset on iOS Mixin and standard mobile browsers.

#### Native floating capsule (`••• | ×`) geometry

Verified directly against client layouts:

| Client | Control & size | Offset from top/end | Vertical pill center | Native title bar |
|---|---|---|---|---|
| Android (`fragment_web.xml`) | `web_control` `88dp × 32dp` | `marginTop: 6dp`, `marginEnd: 6dp` | `22dp` | `title_ll` `44dp` (`icon_iv` `30dp`, `title_tv` `marginEnd: 100dp`) |
| iOS (`WebView.xib`) | `pageControlView` `88pt × 40pt` | `top: 0pt`, `trailing: 10pt` | `20pt` | `titleWrapperView` `44pt` |

Layout rules that keep Android and iOS pixel-aligned:

1. **Flat full-width sticky topbar** (`44px` tall on mobile; `min-height: 52px` on Desktop immersive) — never float a rounded pill navbar behind Mixin's native capsule (double-pill collision).
2. **Reserve `padding-inline-end: 104px`** (`88 + 6..10 + 6..10`) on immersive topbars so right-edge actions never slide beneath the capsule.
3. **Match mobile immersive control heights** (`30px` brand mark, `32px` CTA/avatar pills) to align visually with Mixin's `32px` capsule.
4. **Don't mirror `•••`:** avoid placing a three-dot menu icon beside Mixin's native `••• | ×` capsule (use a distinct hamburger `☰` or settings icon). Budget horizontal space for `360px` Android and `375px` iOS widths (`360 - 12 - 104 = 244px` usable).

#### Popovers, dialogs, and soft keyboards

- **Popover UA defaults:** native `[popover]` styles (`inset: 0; margin: auto`) can fight JS positioning in Android/iOS WebViews. Set `inset: auto; max-height: min(75dvh, 32rem); overflow-y: auto;` on positioned menus, and keep z-index above sticky headers for non-top-layer fallbacks.
- **Viewport clamping & capsule clearance:** clamp popover coordinates against `window.visualViewport?.width` / `height` (falling back to `documentElement.clientWidth` / `clientHeight`) so soft keyboards don't push menus off-screen, and enforce a `>= 50px` top gutter when `immersive === true` so flipped menus never cover the `44px` native capsule.
- **Tall mobile bottom sheets:** cap **both** `<dialog>` and its inner flex `.dialog-panel` at `max-h-[calc(100dvh-4.5rem)]` with `flex flex-col overflow-hidden` on the panel and `flex-1 min-h-0 overflow-y-auto` on the scroll body. Setting `max-h` only on `<dialog>` (which has `overflow: hidden`) clips the submit button on short viewports instead of scrolling.
- **Fixed bottom bars:** any mobile fixed composer/toolbar needs matching bottom padding on `<main>` or the page container (`calc(<bar-height> + var(--safe-bottom))`) so it doesn't obscure the final row or pagination.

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
- **Balance proofs**: `getAssets(ids, cb)` returns the user's balances for chosen assets — but mobile gates it (verified from `MixinWebViewController.reportAssetsIfVerified` ios-app and `WebFragment.getAssets` android-app): (1) every id must be a uuid (an **empty list returns the full token list** on Android/iOS); (2) the **current page's host must equal the app's Home URL host** — calling it from another whitelisted page fails with `[]`; (3) the app must be **verified** or the user must have granted it `ASSETS:READ` via OAuth (`GET /authorizations?app=` is consulted live). Desktop stubs it to immediately return `'[]'`.
- **Action proofs**: `getTipAddress` / `tipSign` work **only on Android** (TIP authorization sheet; signature is secp256k1 hex). iOS `v7.3.0` always rejects with empty strings; Desktop stubs both to immediately return `''`. Never make them the only path — wrap with OAuth + server-side TIP flows for iOS/Desktop users. `signBotSignature` works on **all three platforms** for verified bots (with Resource Pattern match).

## Verify it worked

- **Open on all three platforms**: `getMixinContext().platform` must report `iOS` / `Android` / `Desktop` respectively on real devices; in a desktop browser without Messenger it returns `{}` — confirm your fallback renders.
- **Handoff + whitelist**: from chat, tap your APP_CARD → page opens in webview (not external browser); `conversation_id` matches the chat you sent the card to; with the domain removed from Resource Patterns the tap no longer opens it.
- **Safe areas & immersive header**: with `viewport-fit=cover` on real Android & iOS immersive devices, confirm zero extra gap above the topbar (`--safe-top: 0px`), zero extra gap below the bottom tab bar on Android (`--safe-bottom: 0px`), preserved home indicator inset on iOS (`--safe-bottom: env(safe-area-inset-bottom, 0px)`), `44px` header centered against the native `••• | ×` capsule with `104px` right clearance, and no horizontal overflow at `360px` (Android) or `375px` (iOS).
- **Theme**: flip OS light/dark or in-app toggle → page follows (`ctx.appearance` / `prefers-color-scheme`), single `<meta name="theme-color">` carries `#RRGGBB` hex, `reloadTheme()` recolors the native status bar & capsule immediately, and full-page morphs / locale switches preserve the selected theme.
- **Popovers & dialogs**: with a soft keyboard open or short screen height, popovers clamp inside `visualViewport` below the `50px` immersive top line and tall bottom sheets scroll cleanly inside `calc(100dvh - 4.5rem)` without clipping their submit button.
- **Bridge calls**: `getAssets(['c94ac88f-…'])` callback returns the XIN balance on mobile (`[]` on Desktop); `close()` returns to the chat on all three platforms.

## Sources

- node: `@mixin.dev/mixin-node-sdk` 7.7.2 — `dist/index.d.ts` (WebViewApi, Context, WebviewAsset, window bridges), `dist/index.js` (2026-12-29)
- iOS client: `MixinNetwork/ios-app` master @ 2026-12-28 (`49e63e01`, v7.3.0) — `WebViewMessageHandler.swift`, `MixinWebViewController.swift` (`0ccfafc6`, `17237411`), `WebViewController.swift`, `WebView.xib`, `MixinWebContext.swift`
- Android client: `MixinNetwork/android-app` master @ 2026-12-29 (`911ff16c`, v7.3.1) — `WebActivity.kt`, `SystemUIManager.kt` (`fe4b6a02`, `1be6dc16`), `WebFragment.kt` (`a28fbb94`, `573c5bce`), `JavaScriptCallback.kt`, `fragment_web.xml`
- Desktop client: `MixinNetwork/flutter-app` main @ 2026-12-28 (`651b016a`, v7.1.6+637) — `lib/utils/web_view/desktop/bot_window.dart` (`9df3b582`, `992b922d`)
- docs: app/getting-started/create-app.md (Home URL, Resource Patterns, Immersive)
- docs: app/design/{overview,title-bar,dark-mode,immersive-mode,floating-menu,color,sticker,user-interaction}.md (docs content 2026-08-02)
- go: `bot-api-go-client/v4` v4.1.1 `blaze.go` `SendAppCard`; APP_CARD payload limits → messaging.md
