# Recall – Learning Hub

A static learning site. Open `index.html` in any browser, or host it on GitHub Pages.

## Publish on GitHub Pages (one time)
1. Create a new GitHub repository (for example `recall`). Public repos work on all plans.
2. Upload `index.html` to the root of the repo (Add file → Upload files → Commit).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then **Save**.
5. After about a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Update regularly
- Open `index.html` in GitHub (pencil icon), or edit it locally and commit.
- Add content in the data section near the top of the script: `TOPICS` (tiles), `KEYWORDS`, and the questions list.
- Commit the change. GitHub Pages redeploys automatically in about a minute.
- Hard-refresh the browser (Ctrl/Cmd + Shift + R) if you don't see the update.

## Tips
- Keep a copy of each working version using git history, so you can roll back with one click.
- Test locally by double-clicking `index.html` before committing.
