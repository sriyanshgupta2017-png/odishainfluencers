# Odisha Influencers (`odishainfluencers.com`)

SEO-first, dark-theme neumorphic Coming Soon & Early Access website for **Odisha Influencers**, hosted on GitHub and Cloudflare Pages with zero external render-blocking dependencies.

## Project Files

- `index.html` — Dark neumorphic Coming Soon landing page with launch notification signup, Brand Early Access & Creator Waitlist modals, local Odisha SEO sections (cities & categories), FAQ accordion, and JSON-LD structured data (`Organization`, `WebSite`, `WebPage`, `FAQPage`).
- `robots.txt` — Search engine crawl rules pointing to `https://www.odishainfluencers.com/sitemap.xml`.
- `sitemap.xml` — XML sitemap for `https://www.odishainfluencers.com/`.
- `_headers` — Security headers applied by Cloudflare Pages.

## Connect Forms to Your Email (Formspree or Web3Forms)

The three forms in `index.html` (`#notify-form`, `#collab-form`, and `#join-form`) work out of the box in Demo Mode and can send real email notifications in 2 minutes:

1. Create a free form at [https://formspree.io/](https://formspree.io/) (or get an Access Key from [https://web3forms.com/](https://web3forms.com/)).
2. In `index.html`, replace `YOUR_FORMSPREE_NOTIFY_ID`, `YOUR_FORMSPREE_FORM_ID`, and `YOUR_FORMSPREE_JOIN_ID` with your Formspree form IDs (or switch `action` to `https://api.web3forms.com/submit` and uncomment the `access_key` input).
3. Commit and push to GitHub.
