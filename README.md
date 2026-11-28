# Tayabas City Local Public Museum — complete bundled walkthrough

This package uses your **uploaded modernized heritage 3D walkthrough HTML** as its design foundation. It preserves the six interconnected museum zones, 26 wall artworks, eight low-poly 3D handicraft objects, guided auto-tour, and Curator Studio.

## Open on Mac

1. Unzip the archive. Open Terminal inside the **Tayabas_Museum_Complete** folder, where `index.html` is located.
2. Run `python3 -m http.server 8000` (or `python -m http.server 8000` if appropriate).
3. Open **http://localhost:8000** in Chrome or Safari. **Keep Terminal running**; `Ctrl+C` stops the server.

All 34 exhibited images are included in artist/collective-named folders beside `index.html`, and will load automatically. You do **not** need to use Curator Studio's folder loader. The original Archive supplied 35 images; one extra EM-AR Handicraft photo is kept in its source folder but is not assigned an exhibit in the supplied HTML. The app needs an internet connection for its CDN-hosted Three.js, Tailwind, and fonts.

## Improvements to this package

- Matched and bundled all 34 referenced exhibition images from the supplied Archive; original filenames and artist folders retained.
- Added a **Day / Night** switch using existing lighting, without introducing new expensive shadow systems.
- Switched default rendering to **Eco (1.0x pixel ratio)** and made Smooth a gentler **1.25x** option. Open Curator Studio to switch quality.
- Corrected initial FPS UI (measures actual FPS rather than implying a fixed 60 FPS).
- Minor correct-color handling for uploaded artwork textures, and pauses heavy render work when the tab is hidden.
- Preserved the existing low-poly 3D handicrafts rather than substituting flat photographs.

## Important research caveats

This is a conceptual exhibit design, not a measured reconstruction or an official website of Casa Comunidad de Tayabas. The app's artist/collective attributions come from supplied source folders. **The specific artwork titles, dates, media, and curatorial descriptions appearing in the uploaded HTML have not been independently verified.** Treat those fields as editable provisional labels before presenting the project publicly. 3D craft shapes are interpretations of images, not physical scans.

Original source images have not been altered. For public distribution, confirm exhibition rights and attribution with the artists/collectives.
