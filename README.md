# FieldMark v0.1

Standalone, mobile-first PDF markup prototype. This is a source-code starter, not a hosted application.

## Run locally

1. Install Node.js 20.19+ or 22.12+.
2. In this folder run `npm install`.
3. Run `npm run dev` and open the local address printed in the terminal.
4. To build for hosting, run `npm run build`. Host the `dist` directory on any static HTTPS web host.

## Current features
- Multipage PDF upload and navigation
- Zoom and pan (browser scrolling in pan mode)
- Freehand pen, lines, rectangles, arrows, text
- Undo/redo and per-page clear
- Per-page two-point scale calibration and approximate linear measurements
- Export marked-up multipage PDF (original pages preserved)

## Known limitations
- This is an early prototype and has not been field-tested.
- No autosave, offline installation, persistent annotations, page thumbnails, cloud shapes, image insertion or pressure sensitivity yet.
- Exported markups are flattened into the PDF page, not editable PDF annotations.
- Measurement calibration is session-only; verify field dimensions independently.
- Encrypted PDFs may not open/export.
- On touch devices, select Pan to scroll; select a markup tool to draw. Pinch zoom gestures are not yet custom-implemented.
- No user data is sent to an application server; files are processed locally in the browser.
