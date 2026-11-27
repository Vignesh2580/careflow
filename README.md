# CareFlow Claims Copilot

A static, single-user browser demo. GitHub Pages can host it as a website: visitors open the published URL directly, with no Node.js, npm, or server to start.

## Publish on GitHub Pages

1. Push this project to a GitHub repository on the `main` or `master` branch.
2. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
3. The included workflow publishes the site on each push. Open the **Actions** tab and the Pages deployment job for its URL. A project site URL is usually `https://<owner>.github.io/<repository>/`.

## Gemini AI

1. Get your own key from [Google AI Studio](https://aistudio.google.com/apikey).
2. In CareFlow, select **Set Gemini key** and paste it into Settings.
3. Upload a PDF/JPG/PNG and select **Analyze**. Confirm that you are authorized to send that file to Google.

The key is held in browser memory for that tab only; it is not saved in project files or local storage. The selected document and limited claim context are sent directly from your browser to Google's Gemini API. Google API usage may incur charges. On a public GitHub Pages site, each visitor must provide their own key. Never put a Gemini key in the repository or website source. If analysis cannot connect, check the key, model, quota, internet access, and browser network/CORS errors.

## What stays in the browser

Claims, activity, and uploaded files are stored in that visitor's browser using local storage and IndexedDB. They are not encrypted, synced, or shared with another visitor or device. Clearing browser site data removes them. Downloaded files are the original uploaded files. GitHub Pages does not provide this app with a database, user accounts, or shared reviewer access.

The `.careflow-data/` folder is local demo data and is intentionally excluded from Git. Keep it private; do not force-add it.

The sample claims are fictional. This is a demo—not an insurer, hospital, TPA, or clinical-guideline integration; not a full claim-packet validator; and not certified for HIPAA, DPDP, or other regulatory compliance. Gemini may return incorrect extractions or citations. It never makes a final claim decision; verify every result against the source. **Do not use real patient information or a shared API key in this browser-only version.**
