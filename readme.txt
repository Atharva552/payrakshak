PAYRAKSHAK — PWA DEPLOYMENT PACKAGE

App branding:
- App name: PayRakshak
- Full name/tagline: PayRakshak — Check Before You Pay
- Suggested Android package ID: com.checkbeforepay.app

Files:
- index.html: updated PayRakshak application
- manifest.webmanifest: installable app metadata (short name: PayRakshak)
- sw.js: basic offline caching
- icons/: app icons

WEB DEPLOYMENT WITH NETLIFY:
1. Sign in at https://app.netlify.com/drop
2. Extract this ZIP file.
3. Drag the complete 'check-before-you-pay-pwa' folder into Netlify Drop.
4. Wait for deployment and open the HTTPS URL Netlify provides.
5. Test the app on desktop and Android.

ANDROID PACKAGING:
1. After the website is live, visit https://www.pwabuilder.com/
2. Enter your Netlify HTTPS URL and run the PWA checks.
3. Resolve any important manifest or service-worker issues.
4. Choose Android packaging and generate an APK for testing and an AAB for Google Play, if offered.
5. Test the APK on your own Android device before sharing.
6. For Google Play, complete the current Play Console app listing, testing, privacy and policy requirements.

IMPORTANT:
- The app stores supplier details in browser localStorage only; data is not synced across devices.
- Clearing browser/site data can delete saved suppliers.
- Do not store complete bank account numbers, OTPs, PINs, passwords or other secrets.
- Payment and link checks are warning aids only. They do not verify bank-account ownership or guarantee a link is safe.
