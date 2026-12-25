# CleanMeta

A 100% client-side browser tool to inspect hidden metadata, detect geolocation coordinates, edit editable tags, and strip metadata locally—built to run in a single `index.html` file on GitHub Pages.

## What It Does

* **100% Local Processing:** Files are read and processed in your browser memory. Nothing is uploaded to a server.
* **Deep Metadata Inspection:**
  * **Images (`JPEG`, `PNG`, `WebP`):** Reads EXIF, IPTC, XMP, GPS data, and PNG metadata/profile chunks (`tEXt`, `iTXt`, `zTXt`, `eXIf`, `iCCP`) via `exifr` and byte inspection, plus shows a short SHA-256 prefix.
  * **PDFs (`PDF`):** Inspects PDF header version, encryption flag, XMP packet presence, page count, and document info fields (`Title`, `Author`, `Subject`, `Keywords`, `Creator`, `Producer`, and dates) via `pdf-lib`.
  * **Audio (`MP3`):** Parses ID3v2 frames (`TIT2`, `TPE1`, `TALB`, `TYER`, `TDRC`, `TCON`, `COMM`, `APIC`, etc.), ID3v1 tags, and audio stream byte boundaries.
  * **Office Archives (`DOCX`, `XLSX`, `PPTX`):** Reads `docProps/core.xml`, `docProps/app.xml`, `docProps/custom.xml` presence, and archive entry lists via `JSZip`.
* **Geolocation Detection:** Highlights latitude and longitude coordinates when found and provides an OpenStreetMap link to check the location.
* **Sensitive Tag Highlighting & Filtering:** Flags `GEO` and `SENSITIVE` fields in the table, with a live search filter and a **Sensitive Only** toggle.
* **Manual Metadata Editor:** Lets you edit and save updated copies (`*-edited.*`) for **PDFs**, **Office files (`DOCX`, `XLSX`, `PPTX`)**, and **MP3 ID3v2.3 tags**.
* **Stripping, Batch ZIP & Verification Diff:**
  * **Strip & Download Clean Copy:** Downloads a `*-clean.*` file (re-encoded via HTML `<canvas>` for images, info/XMP fields cleared for PDFs, ID3 tags removed for MP3s, and core/app/custom XML properties cleared for Office files).
  * **Strip All to ZIP:** Bundles cleaned copies of all supported queued files into `cleanmeta-batch-cleaned.zip`.
  * **Before & After Diff:** Compares removed, changed, and remaining tags after stripping or editing.
* **Export & Theme:** Copy extracted metadata as **JSON** or a **Markdown** table, load multiple files into a queue, and switch between dark and light themes.

## How to Use It

1. **Open the page** in your browser (either your GitHub Pages URL or `index.html` locally).
2. **Drop one or more files** into the upload box, or click it to pick files.
3. **Switch files (if multiple):** Use the file buttons in the queue bar above the card to inspect each loaded file.
4. **Review metadata & geolocation:**
   * Check the red geolocation banner if coordinates are detected.
   * Use the search box or **Sensitive Only** button to focus on identifying fields.
   * Click **Copy JSON** or **Copy Markdown** if you want to copy the report.
5. **Strip or edit:**
   * Click **Strip & Download Clean Copy** to remove metadata and download a `*-clean.*` file, or **Strip All to ZIP** to clean a batch at once.
   * Or scroll to **Manual Metadata Editor**, change or clear fields (with **Clear All Fields**), and click **Save Edited Copy** to download a `*-edited.*` file.
   * Check the **Before & After Verification Diff** section afterward to see what changed.

## Hosting on GitHub Pages

1. Create a repository on GitHub and add `index.html` (and optionally this `README.md`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose your branch (such as `main`) and `/ (root)`, and save.
4. Once published, open `https://<your-username>.github.io/<your-repo-name>/`.

## Notes & Limitations

* **External CDN libraries:** The page loads `exifr`, `pdf-lib`, and `JSZip` from `cdn.jsdelivr.net`, so an internet connection is needed to load those scripts (and the browser caches them afterward).
* **Image re-encoding:** Stripping images through `<canvas>` removes embedded metadata by re-encoding pixels, which can alter compression or file size and does not write custom EXIF tags back into image files.
* **Encrypted or unusual files:** Encrypted PDFs or non-standard file structures may limit what can be read or modified in the browser. Always double-check sensitive files before sharing.
