# Twinkle Refrigeration Free Quotation Portal

## Included
- `index.html`: portal home page with Make New Quote and Previous Quotes.
- `quotation.html`: quotation builder with product catalogue, GST calculations, saved quotations in browser storage, and print-to-PDF.

## Free hosting
This is a static website and can be hosted on a free static-site plan (for example, Render Static Sites).

1. Create a GitHub repository and upload the two HTML files to its root.
2. In Render, choose **New + → Static Site** and connect that GitHub repository.
3. Use the repository's main branch.
4. Leave Build Command blank.
5. Set Publish Directory to `.` (dot).
6. Deploy. Render will provide a public `*.onrender.com` URL.

## Important limitations
- The quotation builder saves records and catalogue data in the current browser/device using local storage.
- PDF export uses the browser's Print dialog: choose **Save as PDF**.
- The Previous Quotes card currently explains the local-storage limitation. To get a shared register across devices/users, connect a Google Sheet or database. Do not store customer records in a public sheet without suitable access controls.
- Fill in business address, phone, GSTIN, product catalogue and verified GST/HSN rates before issuing quotations.
- This package does not create or publish a Render account/site. Publishing requires signing in to Render and connecting a GitHub repository.
