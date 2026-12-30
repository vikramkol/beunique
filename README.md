# Beunique corporate portfolio website

A static, mobile-responsive HTML/CSS/JavaScript portfolio. No framework, npm installation, database, build step, analytics, or backend is required.

## 1. Before publishing

Open `index.html` in VS Code. Review all content and replace these placeholders:

- Business email address (use a monitored business inbox).
- Business phone number (use a number you are comfortable publishing).
- Registered business address (use the exact, appropriate organisation address; remember the website is public).
- Terms & conditions URL, once a valid page exists (or remove the pending text).
- Confirm that **Beunique** is the exact legal name in your D-U-N-S record and that Be Unique Jewellery, WireLab Studio and WireLab really operate under this organisation.
- Confirm the current WireLab Privacy Policy and account deletion links. These are the existing URLs supplied earlier, not newly generated policies.
- Replace the illustrative jewellery photo and app concept with your own genuine brand assets when available.

Do not include your D-U-N-S number, private documents, passwords, or sensitive personal information on the public site. A corporate portfolio is not an online shop; this website has no checkout or store functionality.

## 2. Preview

Extract the ZIP and open `index.html` in your browser, or use the VS Code Live Server extension. The site works without a build step. Resize your browser to inspect mobile navigation.

## 3. GitHub Pages: free public hosting

1. Sign in to GitHub and create a new **public** repository named `beunique` (assuming that name is available).
2. Upload the contents of the extracted project directory directly to the repository root. Do not upload the ZIP or a nested project directory.
3. Confirm that the repository root contains `index.html`, `styles.css`, `script.js`, `assets/`, `README.md`, and `.nojekyll`.
4. In the repository, go to **Settings → Pages**.
5. Select **Deploy from a branch**, choose **main** and **/(root)**, then save.
6. Wait for the deployment workflow to finish, then click the live site link shown in Pages settings.

If your GitHub username is `vikramkol` and your repository is `beunique`, the expected URL is:

https://vikramkol.github.io/beunique/

This is an example URL, not a confirmed live deployment.

Git commands (alternative to uploading through GitHub; run within the extracted folder, after creating an empty public repository):

```bash
git init
git add .
git commit -m "Create Beunique corporate portfolio"
git branch -M main
git remote add origin https://github.com/vikramkol/beunique.git
git push -u origin main
```

Official GitHub guidance: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 4. Google Search Console website verification

1. Open https://search.google.com/search-console/welcome and sign in with the Google account used for your Play Console registration, if possible.
2. Add a **URL prefix** property with the exact published site URL including its project path and trailing slash. For example, `https://vikramkol.github.io/beunique/`.
3. Choose the **HTML tag** verification method and copy the exact meta tag Google supplies.
4. Edit `index.html`. In the `<head>` section, immediately below the Google Search Console comment, paste the real tag. Example structure (not a working token):

```html
<meta name="google-site-verification" content="YOUR_ACTUAL_GOOGLE_TOKEN">
```

5. Commit and push the update to GitHub, wait for the Pages deployment, and open the public URL. Verify that the actual meta tag is present in the page source.
6. Return to Search Console and click **Verify**. Keep the verification tag on your published website.

Alternative: If you choose the HTML file method, upload Google's exact downloaded verification file to the repository root, deploy, and check that the file URL supplied by Search Console opens publicly before clicking Verify.

Official Search Console guidance: https://support.google.com/webmasters/answer/9008080

## 5. Link it to your developer account

In Google Play Console, go to the organisation website verification prompt in your account registration or account details. Enter the exact verified live URL. Request website verification/association and complete any approval prompts. If Search Console uses a different account, its verified owner may need to approve the request. Check the resulting status in Play Console.

Google's Android developer identity verification guidance: https://support.google.com/android-developer-console/answer/16641416

Ownership verification does not guarantee organisation verification or app approval. Google may require additional checks. No verification request has been submitted on your behalf.

## 6. Customisation

Colours and typography are defined at the top of `styles.css`. The logo is editable text. The site includes semantic sections, keyboard-accessible navigation, a mobile menu, and reduced-motion support. No external font or JavaScript dependencies are needed.
