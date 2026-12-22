# PRERNA STUDY CLASSES — TARGET 2028 BATCH (Physics)

Password-protected static lecture archive.

- **Live page:** https://kaiso-666.github.io/physics-lessions/
- `index.html` · `style.css` · `app.js` — the complete site

## How it works

- The lecture list (120 Physics lectures from the TARGET 2028 BATCH) is stored only as an
  **AES-256-GCM encrypted payload** embedded in the obfuscated `app.js` (key derived with
  PBKDF2-SHA256, 310,000 iterations, random salt + IV).
- Nothing is decrypted until the shared password is entered; a wrong password yields an
  authentication error, and the decrypted lecture data lives only in page memory (never in
  storage, cookies, or the repo).
- No plaintext lecture list, video IDs, titles or metadata are stored in this repository.
- Playback happens on YouTube via the embedded player or external link. No video files are
  hosted here; thumbnails are hotlinked from `i.ytimg.com`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Login gate + gallery shell (CSP-locked, no inline script) |
| `style.css` | Styling |
| `app.js` | Obfuscated client: AES-GCM unlock, gallery, search, sort, player modal |
