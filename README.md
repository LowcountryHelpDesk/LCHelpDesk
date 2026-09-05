# Lowcountry Help Desk Website

A simple static website ready for GitHub Pages.

## Files

- `index.html` — main website
- `styles.css` — site styling
- `script.js` — mobile navigation and footer year
- `assets/sc-palmetto-crescent.png` — favicon
- `assets/hero-lowcountry.svg` — decorative Lowcountry background

## Publish with GitHub Pages

1. Create a new GitHub repository, for example:
   `lowcountry-help-desk`
2. Upload all files from this folder to the repository.
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the **main** branch and `/ (root)` folder.
6. Save.

GitHub will provide the public Pages URL.

## Custom domain

If you own a domain such as `lchelpdesk.com`, you can add it under the repository's
**Settings → Pages → Custom domain** section after your DNS is configured.

## Using your existing logo

If you have your finished Lowcountry Help Desk logo:

1. Add it to `assets/` as `logo.png`.
2. Replace this in `index.html`:

```html
<span class="brand-mark" aria-hidden="true">☾🌴</span>
```

with:

```html
<img src="assets/logo.png" class="logo-image" alt="Lowcountry Help Desk logo">
```

Then add this to `styles.css`:

```css
.logo-image {
  width: 58px;
  height: 58px;
  object-fit: contain;
}
```

## Contact information currently included

- Phone: 843-900-1255
- Email: Support@LCHelpdesk.com


## Pricing page

The site now includes:

- `pricing.html` - customer-friendly pricing page
- `assets/Lowcountry-Help-Desk-Service-Pricing-Guide.pdf` - original two-page branded pricing guide

The top navigation includes a **Pricing** link. The pricing page includes both the residential/home-office rates and small-business rates, plus buttons to view or download the PDF.

- `CNAME` - keeps the GitHub Pages custom domain set to `LCHelpDesk.com`
