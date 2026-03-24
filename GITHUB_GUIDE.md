# How to Upload to GitHub for Play Store Links

Follow these steps to host your Privacy Policy and `app-ads.txt` on GitHub for free.

## 1. Create a New Repository
1. Log in to [GitHub](https://github.com/).
2. Click the **+** icon at the top right and select **New repository**.
3. Name it something like `abyss-arrows-web` or `ankit-games`.
4. Make sure it is **Public**.
5. Click **Create repository**.

## 2. Upload the Files
1. In your new repository, click **uploading an existing file**.
2. Drag and drop all files from the `github_pages` folder I created for you:
   - `index.html`
   - `privacy.html`
   - `app-ads.txt`
   - `README.md`
3. Click **Commit changes**.

## 3. Enable GitHub Pages
1. Go to the **Settings** tab of your repository.
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment**, change the Branch to `main` (or `master`) and folder to `/ (root)`.
4. Click **Save**.
5. Wait 1-2 minutes. You will see a message: "Your site is live at..."

## 4. Play Store Links
Once live, your links will look like this:

- **Store Listing Website / Support URL**: `https://yourusername.github.io/your-repo-name/`
- **Privacy Policy URL**: `https://yourusername.github.io/your-repo-name/privacy.html`
- **Developer Website (for app-ads.txt)**: `https://yourusername.github.io/your-repo-name/` (AdMob will find `app-ads.txt` at the root automatically)

---
*Note: Replace `yourusername` and `your-repo-name` with your actual GitHub username and the name you gave your repository.*
