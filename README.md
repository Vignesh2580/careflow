# CareFlow Claims Copilot

A static, single-user browser demo. GitHub Pages can host it as a website: visitors open the published URL directly, with no Node.js, npm, or server to start.

## Publish on GitHub Pages

1. Push this project to a GitHub repository on the `main` or `master` branch.
2. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
3. The included workflow publishes the site on each push. Open the **Actions** tab and the Pages deployment job for its URL. A project site URL is usually `https://<owner>.github.io/<repository>/`.

## Gemini AI

1. Get your own key from [Google AI Studio](https://aistudio.google.com/apikey).
2. In CareFlow, select **Set Gemini key**, enter the key and model, then choose **Verify & save**. CareFlow checks model access with Google before marking the key ready; this check does not send claim files.
3. Upload the claim packet's PDFs/JPGs/PNGs and select **Analyze packet**. Confirm that you are authorized to send those files to Google.

The key is held in browser memory for that tab only; it is not saved in project files or local storage. The selected documents and limited claim context are sent directly from your browser to Google's Gemini API. Google API usage may incur charges. On a public GitHub Pages site, each visitor must provide their own key. Never put a Gemini key in the repository or website source. If analysis cannot connect, check the key, model, quota, internet access, and browser network/CORS errors.

## What stays in the browser

Claims, activity, and uploaded files are stored in that visitor's browser using local storage and IndexedDB. They are not encrypted, synced, or shared with another visitor or device. Clearing browser site data removes them. Downloaded files are the original uploaded files. GitHub Pages does not provide this app with a database, user accounts, or shared reviewer access.

The `.careflow-data/` folder is local demo data and is intentionally excluded from Git. Keep it private; do not force-add it.

The sample claims are fictional. This is a demo—not an insurer, hospital, TPA, or clinical-guideline integration; not a full claim-packet validator; and not certified for HIPAA, DPDP, or other regulatory compliance. Gemini may return incorrect extractions or citations. It never makes a final claim decision; verify every result against the source. **Do not use real patient information or a shared API key in this browser-only version.**

## Demo scope

### Minimum scope

- Analyzes an uploaded multi-file packet (PDF, JPG/JPEG, PNG; 25 MB per file and 15 MB total per Gemini request) to extract key fields and identify bills, discharge summaries, policy documents, and patient IDs
- Checks policy topics including waiting periods, exclusions, sub-limits, and network status, showing clause references and source quotes when available
- Uses a clearly labeled synthetic demo policy and illustrative length-of-stay table; these are not real insurance or clinical guidance
- Flags possible missing documents, repeated charges/duplicate invoices, cross-document mismatches, and billing signals for reviewer verification
- Shows claim status, owner, pending action, delay reason, and local approve/query/reject actions
- Provides filename-level packet completeness checks, possible exact duplicate-claim matching among local records, a local activity timeline, and CSV audit export
- Generates a plain-language patient update with missing-document suggestions and any tentatively supported findings; amount owed is explicitly not calculated
- Includes ten fictional synthetic claim records for demo navigation

### Bonus scope

- Length-of-stay checking against a short synthetic guideline table
- Vision/document analysis for PDF, JPG, JPEG, and PNG uploads
- Browser speech recognition and text-to-speech for claim-status queries where supported

The current demo uses HTML, CSS, and JavaScript and is hosted as a static browser application; it does not currently have a Python backend. Filename completeness and duplicate matching are heuristic checks. Gemini output can be wrong, network status has no live directory, synthetic rules are illustrative only, and the demo does not calculate coverage, medical necessity, settlement, or patient responsibility. All reviewer actions are local and are not sent to an insurer or hospital. A production implementation would need a secure backend (Python is one option), authentication, encryption, verified insurer policy/network data, clinical governance, integrations, and compliance/security review.
