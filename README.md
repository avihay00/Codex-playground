# Metal Strings Guitar Studio

This is a static website for a guitar teacher portfolio.

## Public Deploy (GitHub Pages)

1. Create a new GitHub repository named `codex-playground` (or any name you want).
2. Push this folder to that repository:
   ```powershell
   git add .
   git commit -m "Initial public site"
   git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
   git push -u origin main
   ```
3. In GitHub: open your repo -> Settings -> Pages.
4. Under **Build and deployment** choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
5. Save and wait about 1-3 minutes.

Your public URL will be:

- `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/`

If your repo is named `username.github.io`, the URL is:

- `https://username.github.io/`

## Notes

- Uploaded media in the page is stored in each visitor's browser (IndexedDB).
- If you want shared uploads across all users, add backend storage/API later.
