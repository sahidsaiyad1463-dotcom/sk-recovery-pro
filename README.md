# SK Recovery Pro

Mobile-first, client-side prototype for a recovery workflow.

## Files
- `index.html` - app structure
- `style.css` - mobile-first styling
- `app.js` - customer records, follow-ups, payments, reports and CSV import/export
- `manifest.json` - installable web app metadata
- `sw.js` - offline shell cache

## Publish with GitHub Pages
1. Upload all files to the repository root.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select branch `main`, folder `/ (root)`, then Save.
5. Wait for the Pages URL to appear.

## Important limitations
This is a demonstration prototype, not a bank-approved system.
- Do not enter real customer or confidential bank information.
- Browser localStorage is not encrypted and is not a secure database.
- GitHub Pages hosts public static site content for this deployment setup; do not put customer data, credentials, secrets or records in the repository.
- Photo/PDF OCR is not implemented. CSV import is supported; selected PDF/image files are not uploaded or parsed.
- CSV export is Excel-compatible. PDF export uses the browser print dialog.
- No authentication, user roles, audit-grade immutable logs, secure backup or compliance controls are implemented.

Obtain written bank IT/security approval and a professional security review before any real deployment.
