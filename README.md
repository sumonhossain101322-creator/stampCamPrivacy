# StampCam privacy policy (GitHub Pages)

## Publish to your public GitHub repo

1. Copy these files into the **root** of your privacy repo:
   - `index.html` (main policy page — use this for Play Console)
   - `.nojekyll` (empty file — stops Jekyll from hiding the layout)

2. On GitHub: **Settings → Pages → Build and deployment → Deploy from branch → `main` → `/ (root)`**.

3. Wait 1–2 minutes. Your URL will be:
   `https://<github-username>.github.io/<repo-name>/`

4. In StampCam `.env` and EAS **production** env:
   ```env
   EXPO_PUBLIC_PRIVACY_POLICY_URL=https://<github-username>.github.io/<repo-name>/
   ```

5. Run `npm run validate:release` in the app project.

## Optional

- Replace the contact email in `index.html` if you use a different support address.
- Update the **Effective** date when you change the policy.

`index.md` is a short readme for the repo; **Play Console needs the HTTPS URL to `index.html`**, which GitHub serves as the site home page.