# GitHub Pages — privacy policy URL

After you push this repo and enable Pages, your privacy policy URL will be:

```text
https://YOUR_GITHUB_USERNAME.github.io/REPO_NAME/privacy-policy.html
```

Example (repo `muslim-daily-adhkar`):

```text
https://reaperakrabawi.github.io/muslim-daily-adhkar/privacy-policy.html
```

## Enable GitHub Pages

1. Push this repository to GitHub (see commands below).
2. On GitHub: **Repository → Settings → Pages**
3. **Build and deployment → Source:** Deploy from a branch
4. **Branch:** `main` → folder **`/docs`** → Save
5. Wait 1–2 minutes, then open the URL above in your browser.

Paste that URL in **Google Play Console → App content → Privacy policy**.

Set in `mobile/.env`:

```text
EXPO_PUBLIC_PRIVACY_POLICY_URL=https://YOUR_GITHUB_USERNAME.github.io/REPO_NAME/privacy-policy.html
```
