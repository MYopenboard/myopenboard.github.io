<p align="center">
  <img src="./logo.png" alt="MYopenboard logo" width="240">
</p>

<h1 align="center">MYopenboard</h1>

<p align="center">
  <strong>Your idea, without borders.</strong><br>
  An infinite, offline-first hand-drawn canvas for sketching, collecting images, and organizing projects directly in your local folders.
</p>

---

## Features

- **Local-First & Private**: No accounts, no servers, no cloud lock-in. Connect any folder on your device via the File System Access API and each project is saved locally as `data.json` plus an `images/` subfolder.
- **Offline-Ready PWA**: Includes `manifest.json` and a Service Worker (`sw.js`) so you can install it and work offline after the first load.
- **Hand-Drawn Sketchbook Interface**: Warm dotted paper aesthetic, ink-outlined controls, SVG hand-drawn icons, and unified `Caveat` handwriting typography.
- **Drawing & Presentation Tools**:
  - **Pen (`P`)**: Pressure-sensitive freehand drawing (supports mouse and stylus).
  - **Highlight (`H`)**: Colors the paper background underneath ink using multiply blending without obscuring pen strokes.
  - **Line (`L`)**: Straight lines (hold `Shift` to snap to 45° angles).
  - **Eraser (`E`)**: Erases stroke segments with a true-to-size cursor independent of zoom (images are protected from the eraser and can be removed with Lasso + `Delete`).
  - **Lasso (`O`)**: Freehand selection loop to select strokes and images, drag to move them, or press `Delete`/`Backspace` to remove them (`Esc` to deselect).
  - **Laser (`S`)**: Temporary glowing pointer trail that fades out automatically without modifying your board.
  - **Pin (`B`)**: Place coordinate bookmarks on the canvas.
- **Custom 3-Color Palettes & Vertical Size Bars**:
  - Separate 3-color palettes for **Pen/Line** and **Highlighter** (saved in `localStorage`).
  - **Click** a color swatch to select it; **double-click** any swatch to customize its color.
  - Vertical irregular SVG tip-size bars showing the active color directly on the bar.
- **Bookmarks & Folders (`Pin`)**:
  - Drop coordinate pins anywhere on the infinite canvas with optional custom names.
  - Choose from 3 V-arrow alignments:
    - `Top-Left` (`↘`): positions the pin at the top-left of the viewport.
    - `Top-Center` (`↓`): positions the pin at the top-center of the viewport.
    - `Top-Right` (`↙`): RTL-friendly alignment that positions the pin at the top-right of the viewport.
  - Organize bookmarks freely or into custom-named, color-coded folders.
- **Infinite Canvas Navigation & Images**:
  - Pan (`Space` + drag, middle/right mouse drag, single-finger touch, or trackpad scroll).
  - Zoom (`Ctrl`/`Cmd` + wheel, pinch-to-zoom, or `+`/`-` toolbar buttons).
  - Reassignable sheet center (`Set center` with confirmation) and `Center` reset button.
  - Drag & drop or paste (`Ctrl`/`Cmd` + `V`) images directly onto the canvas.
  - Full Undo / Redo (`Ctrl`/`Cmd` + `Z`, `Ctrl`/`Cmd` + `Y` or `Ctrl`/`Cmd` + `Shift` + `Z`) across drawing, erasing, lasso moves/deletions, and added images.
- **Offline PDF Export**:
  - Export any project folder directly from its card in the home menu (`Export PDF`), generated completely offline in the browser.

## Browser Requirements

- **File System Access API** requires a Chromium-based browser (**Chrome** or **Edge**) served over a secure context (**HTTPS** or **`localhost`**).
- Designed for **desktop computers and tablets in landscape orientation**.
