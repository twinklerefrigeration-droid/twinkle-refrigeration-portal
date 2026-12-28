# Twinkle Refrigeration Quotation Portal

Files in this folder:
- `index.html` - portal homepage
- `quotation.html` - quotation maker
- `twinkle-logo.webp` - supplied Twinkle Refrigeration logo used on the portal and quotation/PDF

## Deploy / update on Render
1. Upload all four files to the root of the GitHub repository `twinkle-refrigeration-portal`.
2. Keep the files at the repository root (not inside another folder).
3. Commit the changes to the `main` branch.
4. Render should automatically redeploy the connected Static Site. If it does not, open the service in Render and choose Manual Deploy > Deploy latest commit.

No build command is required. Publish directory: `.`

## Current limitations
- Saved quotations and the product catalogue are stored in the current browser/device only.
- PDF export uses the browser's Print > Save as PDF function.
- The Previous Quotes panel is a placeholder and is not connected to a shared register/database.
- Confirm business address, phone, GSTIN and GST treatment before issuing real quotations.
