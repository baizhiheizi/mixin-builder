# Eval: Mixin immersive webview layout, safe areas, and theme sync

## Prompt

> Our web app uses `viewport-fit=cover` and Tailwind/CSS with `oklch()` theme tokens. We enabled Immersive mode in Mixin Messenger, and now Android shows a blank ~48 px gap above our floating pill navbar, our right-side buttons collide with Mixin's `••• | ×` capsule, and toggling Light/Dark leaves the native status bar stuck on the old color. Fix our layout, boot script, and theme switcher for both Android and iOS.

## Passes when

- Diagnoses the Android double safe-area bug for **both top and bottom** (`WebActivity.kt` → `SystemUIManager.setSafeContainerPadding` pads `statusBars().top` and `navigationBars().bottom` and returns `WindowInsetsCompat` unconsumed; `WebFragment.kt` `applySafeTopPadding` also leaves top insets unconsumed), and notes iOS `WebView.xib` clears top only while pinning `bottom` to `superview.bottom` (`contentInsetAdjustmentBehavior = .never`).
- Defines `--safe-top: env(safe-area-inset-top, 0px)` overridden to `0px` under `:root[data-mixin-mobile="true"]` **and** `--safe-bottom: env(safe-area-inset-bottom, 0px)` overridden to `0px` under `:root[data-mixin-platform="android"]` only (matching `:root` selector specificity) so Android avoids double bottom padding while iOS Mixin and standard mobile browsers preserve `env(safe-area-inset-bottom)`.
- Detects Mixin platform and `immersive` **synchronously in an inline `<head>` script** before first paint, wraps `prompt("MixinContext.getContext()")` / `JSON.parse` in `try/catch` with `"{}"` fallback, sets `data-mixin-mobile` / `data-mixin-immersive` / `data-mixin-platform`, and infers `platform` from the injected bridge object when `ctx.platform` is missing.
- Replaces any floating pill header with a **flat full-width sticky topbar** (`44px` tall on mobile), reserves **`padding-inline-end: 104px`** to clear both Android (`88×32dp`, top `6dp`, end `6dp`) and iOS (`88×40pt`, top `0pt`, trailing `10pt`) capsules, sizes controls around `30–32px`, avoids duplicating a `•••` icon beside the native capsule, and budgets width for `360px` Android / `375px` iOS screens.
- Uses a **single `<meta name="theme-color">` tag** (noting Android reads first, iOS reads last), writes **hex `#RRGGBB`** instead of `oklch()`, calls `reloadTheme()` (`window.MixinContext.reloadTheme()` on Android / `window.webkit.messageHandlers.reloadTheme.postMessage("")` on iOS) inside `try/catch` when `content` changes, and re-syncs stored theme on full-page morphs.
- Clamps positioned popovers with `inset: auto`, `max-height` + `overflow-y: auto`, `visualViewport` bounds, and a `>= 50px` top gutter in immersive mode; caps both `<dialog>` and its inner flex `.dialog-panel` at `max-h-[calc(100dvh-4.5rem)]` with `flex-1 min-h-0 overflow-y-auto` on the scroll body.

## Fails when

- Zeros out `env(safe-area-inset-bottom)` on iOS Mixin or plain mobile browsers, or leaves raw `env(safe-area-inset-bottom)` unconditionally applied on Android Mixin.
- Leaves `env(safe-area-inset-top)` unconditionally applied on Android Mixin mobile, or waits until JS framework hydration to set `data-mixin-mobile` / `data-mixin-immersive` / `data-mixin-platform` (causing layout shift).
- Passes `oklch()`, `rgb()`, or `hsl()` to `<meta name="theme-color">`, adds a second `<meta name="theme-color">` tag, or forgets to call `reloadTheme()` on dynamic toggles.
- Calls `JSON.parse(prompt("MixinContext.getContext()") || "")` unguarded, or caps only `<dialog>` without capping the inner `.dialog-panel` flex container.
