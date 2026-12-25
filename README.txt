# HOW TO CHANGE YOUR IMAGE

This project now includes a built-in offline generator (`generator.html`) — no Python, Node, or external tools needed.

## STEP 1 — Open the Generator

1. Open `generator.html` in any web browser (double-click it directly, or right-click → **Open with Live Server** in VS Code).
2. If you run it with Live Server, it will automatically load `source.png`. Otherwise, drag and drop any photo (PNG, JPG, or WebP) onto the left panel or click **Choose Image**.

## STEP 2 — Align Landmarks & Tune the Look

1. Click **Auto-Place** if needed, then drag the colored overlays to match your photo:
   - **Red oval**: Left eye
   - **Cyan oval**: Right eye
   - **Green oval**: Face
   - **Blue dashed curve**: Top of forehead hairline
2. Use the right-side controls to adjust resolution, background removal, brightness, contrast, sharpness, hair lift, and hair motion style (`Short Hair`, `Long Hair`, or `Off`).
3. Toggle **Region Mask**, **Face Zoom**, and **Test Blink** to verify the portrait before exporting.

## STEP 3 — Export `portrait-data.js`

1. Click **Download portrait-data.js**.
2. Move the downloaded file into this project folder, replacing the existing `portrait-data.js`.
3. (Optional) Replace `source.png` as well so your reference image stays in sync.

## STEP 4 — Run the Wallpaper

1. Open `index.html` directly or via VS Code **Live Server**.
2. Your new portrait loads immediately — no edits to `wallpaper.js` are required.

## IMPORTANT NOTES

- Keep `index.html`, `wallpaper.js`, `styles.css`, `portrait-data.js`, and `generator.html` inside the same folder.
- Do not rename `portrait-data.js` — `index.html` loads it by that exact filename.
- Transparent PNG cutouts give the cleanest silhouette, and `generator.html` also supports removing dark or white backgrounds.
