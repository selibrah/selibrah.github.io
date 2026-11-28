# Selibrah Games — Studio Website (`app-ads.txt` + Privacy + Terms)

This lightweight static site satisfies Google Play Console and Google AdMob requirements at **\$0 hosting cost** via GitHub Pages.

## 2-Minute Setup
1. Update `app-ads.txt` with your real Google AdMob Publisher ID (`pub-XXXXXXXXXXXXXXXX`).
2. Create a public GitHub repository named `<your-github-username>.github.io` (or any repo with GitHub Pages enabled on the `main` branch root).
3. Push the files in this `studio-site/` folder to the repository root:
   ```bash
   cd "/Users/rocket/Downloads/Android dev/studio-site"
   git init && git add . && git commit -m "Initial studio site, privacy policy, terms, and app-ads.txt"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
4. Verify these 4 URLs return `200 OK`:
   - `https://<your-username>.github.io/`
   - `https://<your-username>.github.io/privacy-policy.html`
   - `https://<your-username>.github.io/terms.html`
   - `https://<your-username>.github.io/app-ads.txt`
5. Enter `https://<your-username>.github.io` in **Play Console → WordRung → Store settings → Website**, and enter the Privacy Policy & Terms URLs in **App content**. AdMob crawls and verifies `app-ads.txt` within 24–48 hours.
