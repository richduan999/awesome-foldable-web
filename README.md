# Awesome Foldable Web

A curated, no-hype reference of CSS specs, simulated viewport dimensions, testing tools, and reproducible before/after layout patterns for building websites that work cleanly on book-style, clamshell, and tri-fold phones.

## Web Standards & Official Docs

- [MDN: `horizontal-viewport-segments` CSS Media Feature](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/horizontal-viewport-segments) — adapt grids across dual-screen display segments.
- [MDN: Device Posture API](https://developer.mozilla.org/en-US/docs/Web/API/Device_Posture_API) — detect `continuous` vs. `folded` device postures in JavaScript.
- [WebKit Features for Safari 27.1](https://webkit.org/blog/18486/webkit-features-for-safari-27-1/) — iPhone Duo viewport ranges and dual-screen web guidelines.
- [W3C CSS Viewport Module Level 1](https://www.w3.org/TR/css-viewport-1/) — normative specification for viewport segments and zoom constraints.
- [Can I Use: Viewport Segments API](https://caniuse.com/mdn-api_viewport_segments) — live browser support matrix.

## Simulated Foldable CSS Viewports (13 Devices · 52 Postures)

All dimensions are CSS logical pixels (`simulated` from published display specs and DPR; confirm critical flows on physical hardware):

| Device | Cover CSS | Unfolded Inner CSS | Split / Flex | Rotated 90° | Interactive Browser Simulator |
|---|---|---|---|---|---|
| Samsung Galaxy Z Fold 8 | `436×689` | `924×698` | `459×698` | `698×924` | [Samsung Galaxy Z Fold 8 simulator](https://foldcheck.com/galaxy-z-fold-8-simulator) |
| Samsung Galaxy Z TriFold | `412×960` | `1080×792` | `537×792` | `792×1080` | [Samsung Galaxy Z TriFold simulator](https://foldcheck.com/galaxy-z-trifold-simulator) |
| Apple iPhone Duo | `382×580` | `951×585` | `385×571` | `669×867` | [iPhone Duo simulator](https://foldcheck.com/) |
| Samsung Galaxy Z Fold 7 | `412×960` | `750×832` | `372×832` | `832×750` | [Galaxy Z Fold 7 simulator](https://foldcheck.com/galaxy-z-fold-7-simulator) |
| Samsung Galaxy Z Fold 6 | `344×882` | `690×829` | `342×829` | `829×690` | [52-posture foldable test](https://foldcheck.com/foldable-website-test) |
| Samsung Galaxy Z Flip 7 | `361×300` | `411×960` | `411×474` | `960×411` | [Galaxy Z Flip 7 simulator](https://foldcheck.com/galaxy-z-flip-7-simulator) |
| Huawei Mate X8 | `412×889` | `851×881` | `423×881` | `881×851` | [Huawei Mate X8 simulator](https://foldcheck.com/huawei-mate-x8-simulator) |
| Huawei Mate X7 | `393×889` | `804×879` | `399×879` | `879×804` | [Huawei Mate X7 simulator](https://foldcheck.com/huawei-mate-x7-simulator) |
| Huawei Mate XT | `360×797` | `1137×797` | `565×797` | `797×1137` | [Huawei Mate XT simulator](https://foldcheck.com/huawei-mate-xt-simulator) |
| Huawei Pura X | `356×356` | `480×771` | `480×382` | `771×480` | [Huawei Pura X simulator](https://foldcheck.com/huawei-pura-x-simulator) |
| Google Pixel 9 Pro Fold | `412×923` | `824×854` | `409×854` | `854×824` | [Pixel 9 Pro Fold simulator](https://foldcheck.com/google-pixel-9-pro-fold-simulator) |
| OnePlus Open | `403×899` | `818×882` | `406×882` | `882×818` | [OnePlus Open simulator](https://foldcheck.com/oneplus-open-simulator) |
| Microsoft Surface Duo 2 | `448×630` | `928×630` | `448×630` | `630×928` | [Foldable Web QA Guide](https://foldcheck.com/how-to-test-website-on-foldable-screens) |

## Reproducible Before/After Demos Included

Run `foldcheck` against the two HTML files in `demos/` to verify the exact before/after layout fixes:
- `demos/before-40.html` — broken pricing page with rigid `1100px` width, zoom-locked viewport, crease-straddling modal, tall sticky bar, small touch targets, and bare `100vh`.
- `demos/after-100.html` — fluid crease-safe version scoring `100/100` across all 4 postures.

## Testing Tools

- **[Galaxy Z Fold 8 simulator](https://foldcheck.com/galaxy-z-fold-8-simulator)** — Free online browser simulator for testing 436×689 cover, 924×698 wide inner, 459×698 split view, and center-hinge clearance without downloading an APK or Android Studio emulator.
- **[Galaxy Z TriFold simulator](https://foldcheck.com/galaxy-z-trifold-simulator)** — Online 10.0-inch inward tri-fold simulator (412×960 cover, 1080×792 inner with dual vertical creases at 33.3% / 66.7%, 537×792 split view).
- **[FoldCheck](https://foldcheck.com/)** — Free browser-based foldable website simulator (13 devices, 52 postures, 12 automated CSS rules) + zero-dependency Node.js CLI ([CLI docs](https://foldcheck.com/cli) · [GitHub](https://github.com/richduan999/foldcheck-cli)) + GitHub Action ([foldcheck-action](https://github.com/richduan999/foldcheck-action)) + `<6 KB` CSS SDK ([SDK docs](https://foldcheck.com/sdk) · [GitHub](https://github.com/richduan999/foldable-css-sdk)) + Playwright presets ([foldable-device-specs](https://github.com/richduan999/foldable-device-specs)) + [12-point QA checklist](https://foldcheck.com/iphone-duo-website-checklist). *Note: simulated CSS viewports, not physical hardware.*
- **[Chrome DevTools Device Mode](https://developer.chrome.com/docs/devtools/device-mode)** & **[Edge Dual-Screen Emulation](https://learn.microsoft.com/en-us/microsoft-edge/devtools/device-mode/dual-screen-and-foldables)** — Local live DOM/CSS debugging and `localhost` inspection.
- **[Playwright Emulation](https://playwright.dev/docs/emulation)** — Repeatable CI regression across custom foldable viewport descriptors.

## Contributing

Pull requests adding verified foldable device specs, real-world CSS edge cases, or open-source testing tools are welcome. See `CONTRIBUTING.md`.

## License

MIT
