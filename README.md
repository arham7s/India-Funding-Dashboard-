# VCats India — Early-Stage Funding Intelligence (protected)

`index.html` is encrypted with AES-256-GCM (key from the password via PBKDF2-SHA256, 310,000 iterations).
The dashboard markup and all 422 startup records exist only as ciphertext in the file, so the repo can be public:
without the password nobody can read the data, in the browser or in the source.

## Host on GitHub Pages
1. Upload `index.html` to the repo root (no other files needed).
2. Settings → Pages → Deploy from branch → `main` / root.
3. Open `https://<username>.github.io/<repo>/` and enter the password.

The password is shared separately. To change it or update the data, rebuild the file; do not commit the password.
