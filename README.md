# AYURVIGYAN — BAMS learning companion

## Stack
- HTML5, CSS, and vanilla JavaScript
- Tailwind CSS via CDN
- Browser localStorage for locally managed content

Open `index.html` in a modern browser. Internet access is needed for Tailwind CSS and external NCISM curriculum PDFs.

## Learning library
The library contains the three BAMS professional years. Each year opens the official NCISM subject list; each subject links to its curriculum PDF. Previous papers, MCQs, and study resources begin with subject selection.

## Admin demo access code
The demo access code is `123456` in `assets/app.js`. This is a frontend-only demo gate, not secure authentication.

Admin additions are saved in the current browser only. Local PDFs are stored in IndexedDB on that browser and are not included in JSON exports. Public URLs are portable between devices.

## AYUR AI
AYUR AI uses built-in study summaries and locally saved MCQs. It supports BAMS learning topics and declines unrelated software and general knowledge questions. It does not connect to an external AI service or provide personal diagnosis, medicine, dose, or treatment advice. Use prescribed texts, faculty guidance, and applicable NCISM or university documents for authoritative details.
