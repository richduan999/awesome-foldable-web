# Awesome Foldable Web

A curated, no-hype reference of CSS specs, viewport dimensions, testing tools, and reproducible before/after layout patterns for building websites that work cleanly on book-style, clamshell, and tri-fold phones.

## Web Standards & Official Docs

- [MDN: `horizontal-viewport-segments` CSS Media Feature](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/horizontal-viewport-segments) — adapt grids across dual-screen display segments.
- [MDN: Device Posture API](https://developer.mozilla.org/en-US/docs/Web/API/Device_Posture_API) — detect `continuous` vs. `folded` device postures in JavaScript.
- [W3C CSS Viewport Module Level 1](https://www.w3.org/TR/css-viewport-1/) — normative specification for viewport segments and zoom constraints.
- [Can I Use: Viewport Segments API](https://caniuse.com/mdn-api_viewport_segments) — live browser support matrix.

## Simulated Foldable CSS Viewports (13 Devices · 52 Postures)

All dimensions are CSS logical pixels (`simulated` from published hardware specs and DPR):

| Device | Cover CSS | Unfolded Inner CSS | Split / Flex | Rotated 90° | Crease Axis |
|---|---|---|---|---|---|
| Apple iPhone Duo | `466×678` | `890×626` | `442×626` | `626×890` | Vertical 50% (`x=445px`) |
| Samsung Galaxy Z TriFold | `412×960` | `1080×792` | `537×792` | `792×1080` | Dual vertical (`33.3% / 66.7%`) |
| Samsung Galaxy Z Fold 8 | `436×689` | `924×698` | `459×698` | `698×924` | Vertical 50% (`x=462px`) |
| Samsung Galaxy Z Fold 7 | `412×960` | `750×832` | `372×832` | `832×750` | Vertical 50% (`x=375px`) |
| Samsung Galaxy Z Fold 6 | `344×882` | `690×829` | `342×829` | `829×690` | Vertical 50% (`x=345px`) |
| Samsung Galaxy Z Flip 7 | `361×300` | `411×960` | `411×474` | `960×411` | Horizontal 50% (`y=480px`) |
| Huawei Mate X8 | `412×889` | `851×881` | `423×881` | `881×851` | Vertical 50% (`x=425.5px`) |
| Huawei Mate X7 | `393×889` | `804×879` | `399×879` | `879×804` | Vertical 50% (`x=402px`) |
| Huawei Mate XT | `360×797` | `1137×797` | `565×797` | `797×1137` | Dual vertical (`33.3% / 66.7%`) |
| Huawei Pura X | `356×356` | `480×771` | `480×382` | `771×480` | Horizontal 50% (`y=385.5px`) |
| Google Pixel 9 Pro Fold | `412×923` | `824×854` | `409×854` | `854×824` | Vertical 50% (`x=412px`) |
| OnePlus Open | `403×899` | `818×882` | `406×882` | `882×818` | Vertical 50% (`x=409px`) |
| Microsoft Surface Duo 2 | `448×630` | `928×630` | `448×630` | `630×928` | Vertical 50% (`32px` gap) |

## Reproducible Before/After Demos Included

Run `foldcheck` against the two HTML files in `demos/` to verify the exact before/after layout fixes:
- `demos/before-40.html` — broken pricing page with rigid `1100px` width, zoom-locked viewport, crease-straddling modal, tall sticky bar, small touch targets, and bare `100vh`.
- `demos/after-100.html` — fluid crease-safe version scoring `100/100` across all 4 postures.

## Testing Tools

- **[FoldCheck](https://foldcheck.com/)** — Free browser-based foldable website simulator (13 devices, 52 postures, 3D hinge slider, side-by-side compare) + zero-dependency Node.js CLI ([CLI docs](https://foldcheck.com/cli)) + `<6 KB` CSS SDK ([SDK docs](https://foldcheck.com/sdk)). *Note: simulated CSS viewports, not physical hardware.*

## Contributing

Pull requests adding verified foldable device specs, real-world CSS edge cases, or open-source testing tools are welcome. See `CONTRIBUTING.md`.

## License

MIT
