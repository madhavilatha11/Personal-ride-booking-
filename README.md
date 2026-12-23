# Personal Ride Booking — iPhone PWA

A mobile-friendly installable web app for immediate and scheduled ride requests. Customers do not need an account.

## Included
- iPhone-friendly booking form
- Immediate and scheduled ride types
- Passenger, luggage, pickup, destination, phone, and notes fields
- PWA manifest, home-screen icon, and basic offline app-shell caching
- FormSubmit email delivery configured for `madhavilathavallepu11@gmail.com`

## Important limitations
- This starter is a request form, not a dispatch platform. A request is not automatically accepted or confirmed.
- There is no persistent admin dashboard, customer login, live driver tracking, payment processing, fare calculation, or automatic SMS.
- FormSubmit is a third-party service. On the first test submission, the recipient may need to click its activation email before notifications are delivered. Check spam too.
- Do not collect sensitive personal information. Review the provider's privacy terms before public use.

## Publish free with GitHub Pages
1. Create a **public** repository named `personal-ride-booking` under `madhavilatha11`.
2. Upload all four files (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) to the repository root.
3. In repository Settings → Pages, choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
4. Wait for GitHub Pages to publish the site. Its URL should be `https://madhavilatha11.github.io/personal-ride-booking/`.
5. Open that URL and submit a test request. Activate FormSubmit using the email it sends to the configured inbox.
6. Open the live URL in Safari on iPhone → Share → Add to Home Screen.

## QR code
Generate a QR code only after the public GitHub Pages URL is live and verified. The QR should point to the published URL, not this project folder.
