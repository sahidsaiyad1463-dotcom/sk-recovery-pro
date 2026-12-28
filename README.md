# SK Recovery Pro v1.1
Mobile-first recovery workflow prototype.

## Files
- index.html, style.css, app.js
- manifest.json and sw.js for PWA installation/offline shell
- icons/icon-192.png and icons/icon-512.png

## Version 1.1 changes
- Removed Weeks Remaining.
- Dashboard groups customers by actual Overdue Count value (1, 2, 3, ...); cards are clickable.
- Overdue Count and Overdue Amount are separate fields.
- CSV template/import/export updated for overdueCount and overdueAmount.
- Follow-up 1, 2, 3; home visit history; call action; payment updates; report filtering; CSV and print/PDF.
- PWA manifest includes 192px and 512px icons; service worker registered.

## Important
This public GitHub Pages prototype is not a bank-approved or secure system. Browser localStorage is not encrypted. Do not enter real customer or confidential bank information. No OCR is implemented. Obtain written bank IT/security approval and a professional security review before real deployment.
