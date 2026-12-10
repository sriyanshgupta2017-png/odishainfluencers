# Odisha Influencers (`odishainfluencers.com`)

Fast, mobile-first static creator directory and brand collaboration platform for Odisha, built with semantic HTML5, inline critical CSS, zero external render-blocking dependencies, and structured JSON-LD SEO.

## Project Files

- `index.html` — Complete landing page, interactive creator directory, local SEO sections, FAQ accordion, JSON-LD schemas (`WebSite`, `CollectionPage`, `FAQPage`), and accessible booking/onboarding modals.
- `creators.json` — Clean data file containing starter sample creator profiles. Replace or add real Odisha creators here.
- `robots.txt` — Search engine crawl rules pointing to `https://www.odishainfluencers.com/sitemap.xml`.
- `sitemap.xml` — XML sitemap for `https://www.odishainfluencers.com/`.
- `_headers` — Security and cache headers automatically applied by Cloudflare Pages.

---

## 1. How to Connect Forms to Your Email (Formspree or Web3Forms)

Both forms in `index.html` (`#collab-form` for brands and `#join-form` for creators) are pre-configured for **Formspree** or **Web3Forms** so you receive submissions directly in your email inbox with zero backend code.

### Option A: Formspree (Recommended — 2 minutes)
1. Go to [https://formspree.io/](https://formspree.io/) and create a free account.
2. Create **two forms** (or one shared form):
   - **Brand Collab Requests** -> copy its endpoint URL (looks like `https://formspree.io/f/abcd1234`).
   - **Creator Applications** -> copy its endpoint URL (looks like `https://formspree.io/f/wxyz5678`).
3. Open `index.html` and replace the two placeholder `action` URLs:
   - Search for `https://formspree.io/f/YOUR_FORMSPREE_FORM_ID` and paste your Brand Collab form URL.
   - Search for `https://formspree.io/f/YOUR_FORMSPREE_JOIN_ID` and paste your Creator Application form URL.
4. Commit and push your change to GitHub — Cloudflare Pages will automatically redeploy in ~30 seconds.

### Option B: Web3Forms (Free & Unlimited Forms)
1. Go to [https://web3forms.com/](https://web3forms.com/), enter your email address, and click **Create Access Key**.
2. Open `index.html`:
   - Change the form `action` attribute on `#collab-form` and `#join-form` to `https://api.web3forms.com/submit`.
   - Uncomment the `<input type="hidden" name="access_key" value="YOUR_WEB3FORMS_ACCESS_KEY" />` line inside each form and paste your access key.
3. Commit and push to GitHub.

> **Note:** Until you replace `YOUR_FORMSPREE_FORM_ID` / `YOUR_FORMSPREE_JOIN_ID`, both forms run in safe **Demo Mode** so visitors see a clear confirmation preview without broken errors.

---

## 2. How to Replace Sample Creators with Real Creators

1. Open `creators.json` in GitHub (click `creators.json` -> pencil **Edit** icon) or locally.
2. Each creator entry follows this format:

```json
{
  "id": "creator-1",
  "isSample": false,
  "name": "Creator Full Name",
  "handle": "@instagram_or_youtube_handle",
  "city": "Bhubaneswar",
  "niche": "Food & Culture",
  "reachTier": "Micro (25K–100K)",
  "followersLabel": "58K Followers",
  "platform": "Instagram & YouTube",
  "languages": ["Odia", "English"],
  "engagementRate": "5.4%",
  "bio": "Short 1-2 sentence description of content style and audience."
}
```

3. Set `"isSample": false` for real verified creators (which hides the `"Sample Profile"` badge on that card).
4. Keep `city` matching one of the filter cities (`Bhubaneswar`, `Cuttack`, `Sambalpur`, `Puri`, `Rourkela`, `Berhampur`, `Balasore`) and `niche` matching one of the filter niches (`Food & Culture`, `Comedy & Reels`, `Lifestyle & Travel`, `Fashion & Beauty`, `Tech & Education`, `Odia Music & Entertainment`) so filters work seamlessly.
5. Save and push to GitHub — Cloudflare Pages automatically updates the live site.
