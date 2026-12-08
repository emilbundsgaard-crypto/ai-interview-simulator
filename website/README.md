# Website version – deploy

Files: `index.html` (UI), `api.php` (server-side proxy to Claude Haiku 5.5), `.htaccess`, `kb/` (course notes).

1. Copy the note files into `kb/`: everything in `../Database/videos/` and `../Database/coursera/` (flat, `*.md`).
2. Upload `index.html`, `api.php`, `.htaccess` and `kb/` to the sub-folder on the web host (PHP 8 + cURL).
3. On the server, copy `config.example.php` to `config.php` and insert the Anthropic API key. Never commit `config.php`.
4. Open the URL, run an interview, click **Download transcript**.

The browser never sees the API key. `api.php` only accepts three fixed stages (q1, q2, feedback), only reads whitelisted note files, caps answer length and rate-limits each IP to 40 requests/hour.
