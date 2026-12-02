AUTOBOOST website — Netlify starter

1. Open index.html and find:
   const PAYHIP_CHECKOUT_URL = "PASTE_YOUR_PAYHIP_CHECKOUT_URL_HERE";

2. Replace the placeholder with your real Payhip product checkout URL.
   Example format: https://payhip.com/b/XXXXXXXX
   Use the exact URL from your own Payhip product dashboard.

3. Before taking orders:
   - Create and upload the actual digital product files in Payhip.
   - Connect and test a payment provider in Payhip.
   - Add your real business contact details.
   - Add suitable terms, privacy information and any required consumer information.
   - Verify the product price, currency, tax and delivery settings.

4. Publish:
   - Go to https://app.netlify.com/drop
   - Unzip this package.
   - Drag the unzipped autoboost_site folder (or its contents) into Netlify Drop.

The site is a static landing page. The checkout button will show a reminder until the real Payhip URL is added.
