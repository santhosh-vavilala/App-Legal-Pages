# App Legal Pages

A reusable plain HTML/CSS repository for hosting privacy policies, terms and support pages for multiple apps. No npm install, JavaScript, database or build step is needed.

## Folder structure

```
app-legal-pages/
├── index.html             # All apps
├── assets/
│   └── legal.css          # Shared responsive, printable stylesheet
├── still-master/
│   ├── index.html         # Still Master's legal page
│   ├── privacy.html       # Privacy policy
│   ├── terms.html         # Terms and conditions
│   └── support.html       # Support / privacy contact
├── .nojekyll
└── README.md
```

## Before publishing

These are draft legal documents, based on the original Still Master project (local captures, local settings/favorites, no account, optional Google Mobile Ads/AdMob integration). They are not a guarantee of regulatory or app-store compliance, and the publisher must review them against the actual release build.

1. Confirm the legal name of the publisher and replace the publisher placeholder in the support page. The privacy policy links to that identification. Add publisher details directly to other pages if required.
2. Replace the contact placeholder in `still-master/support.html` with an active, monitored email address (and, if applicable, publish any additional contact details required by your jurisdiction). For example:

   ```html
   <p><strong>Contact:</strong> <a href="mailto:YOUR_VERIFIED_EMAIL">YOUR_VERIFIED_EMAIL</a></p>
   ```

3. Verify the exact ad SDK(s) and configuration shipped in production. If the advertisement setup differs (e.g. Unity LevelPlay or additional mediation partners), update section 3 of `still-master/privacy.html` with the actual providers, data types, purposes, privacy policies, consent controls and applicable opt-out choices. If no advertising SDK processes data, remove or revise the ad disclosure accordingly. Also confirm the advertising configuration and age-rating/target-audience requirements, particularly if the app is directed at children.
4. Confirm whether the app uses analytics, crash reporting, a server, remote pose downloads, subscriptions, purchases, or additional permissions. Update the policy and terms for any differences from the original project.
5. Confirm that the data retention/deletion and support processes described are how you actually operate. Set the effective date to the release date and obtain legal review as needed.
6. Update App Store privacy disclosures and Google Play Data safety declarations to match actual data practices, including SDKs. Add a Privacy Policy link inside Still Master (for example, in Settings), not just in the store listing.

The HTML documents have no tracking scripts, cookies set by app code, external fonts, forms or dependencies. The hosting provider may handle access logs; see the provider's privacy terms.

## Host on GitHub Pages

1. Create an empty public GitHub repository named `app-legal-pages`.
2. Extract this archive into a folder. Upload its **contents** (not an extra enclosing folder) into the repository's `main` branch.
3. Go to **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, select **main** and **/(root)**, then Save.
4. Wait for the Pages deployment to finish. Open the site and verify every URL before submitting it to the stores.

Example URLs (replace YOUR-GITHUB-USERNAME with your real account name):

- Home: `https://YOUR-GITHUB-USERNAME.github.io/app-legal-pages/`
- Still Master privacy: `https://YOUR-GITHUB-USERNAME.github.io/app-legal-pages/still-master/privacy.html`
- Still Master terms: `https://YOUR-GITHUB-USERNAME.github.io/app-legal-pages/still-master/terms.html`
- Still Master support: `https://YOUR-GITHUB-USERNAME.github.io/app-legal-pages/still-master/support.html`
- Still Master legal index: `https://YOUR-GITHUB-USERNAME.github.io/app-legal-pages/still-master/`

Use the exact live privacy policy URL in both App Store Connect and Play Console, and the support URL in App Store Connect. These pages are also suitable for any static website host. The relative links work under a GitHub Pages repository path, a custom domain, or when previewing locally.

## Preview locally

Open `index.html` directly in your browser, or run this from the extracted project directory:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Add another app

1. Duplicate the entire `still-master` folder.
2. Rename the new folder to your app slug (for example, `school-connect`).
3. Update all four HTML files to reflect the new app's **own** data practices and terms; do not reuse Still Master's privacy claims blindly.
4. Add another app link in root `index.html`. All app folders share `assets/legal.css`.
5. Commit and push. Existing Still Master URLs remain unchanged.

## References for publisher review

- Apple App Review Guidelines: https://developer.apple.com/app-store/review/guidelines/
- Google Play User Data policy: https://support.google.com/googleplay/android-developer/answer/10144311
- Google Mobile Ads SDK Android data disclosure: https://developers.google.com/admob/android/privacy/play-data-disclosure
- GitHub Pages publishing source: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
