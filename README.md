# National ID Extractor & Photo Viewer

A 100% client-side, zero-server web app hosted on GitHub Pages to:
- View, browse (gallery + table), and zoom ID photos with **Previous / Next** navigation (`←` / `→` / `Esc`).
- Extract **Name**, **National ID**, **Date of Birth** (via your own Gemini API key), and **EXIF GPS** coordinates from local photos.
- Parse `.xlsx` and `.csv` files directly in the browser (using built-in `DecompressionStream`) to preview Google Drive photo links.
- Export results cleanly to UTF-8 CSV (opens directly in Excel).

## Privacy
- No backend server, no analytics, no data storage.
- Your API key, Excel/CSV files, and ID photos stay strictly inside your browser (photos are sent only to Google's Gemini API when you click Start).
- Do not commit personal Excel sheets, ID photos, or API keys to this repository.
