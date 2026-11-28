# Tinibu50kgrant

A responsive, static-first grant discovery website.

## Current build
- Premium navy, gold and white visual identity
- Responsive homepage and mobile navigation
- Featured opportunity countdown (29-day window configured from the initial build date)
- Opportunity categories and featured listing section
- Clearly labelled advertising placement placeholders
- Optional sponsor interstitial with a direct continue action (no forced ad views or clicks)
- Application enquiry popup with browser-side validation and demo reference number
- FAQ, privacy-notice and terms-of-use preview panels
- SEO metadata and favicon

## Important before launch
This is currently a front-end preview. The application form does **not** transmit or store applicant data. Connect a secure backend (for example Firebase) and configure email notifications, abuse protection, retention and privacy controls before accepting real applications.

Tinibu50kgrant is configured as a grant listing/discovery platform. Do not publish a grant as genuine, open or verified until the actual awarding organization, funding amount, eligibility rules, official application URL and closing date have been confirmed. The featured listing is intentionally labelled as pending confirmation.

The countdown is configured to end at **2026-12-27 19:07 WAT** (29 days after the initial build timestamp). Update the `DEADLINE` constant in `index.html` to match the grant provider's official deadline before launch.

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Open the repository Settings.
2. Select **Pages** under **Code and automation**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then Save.
5. GitHub Pages will publish the root `index.html`. See the [GitHub Pages guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Next integration
- Secure Firebase-backed application submission
- Admin-free email notification workflow
- Real opportunity records and official-source verification
- Consent-aware analytics and approved ad network tags
- Full privacy policy, terms and contact details
