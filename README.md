# Skegsmith Marine Website

A static, responsive website for Skegsmith Marine. It is prepared for GitHub Pages and the custom domain `skegsmithmarine.com`.

## Files

- `index.html` - Home page
- `about.html` - About Us page
- `contact.html` - Contact Us page
- `404.html` - Custom not-found page
- `assets/` - CSS, JavaScript, branding and images
- `robots.txt` - Crawler access guidance and sitemap location
- `sitemap.xml` - Public page URLs for search engines
- `llms.txt` - Business and page information for AI discovery tools
- `CNAME` - GitHub Pages custom domain (`skegsmithmarine.com`)

## Publish using GitHub Pages

1. Sign in to GitHub as `skegsmithmarine`.
2. Open the repository `skegsmith-marine`.
3. Upload the **contents** of this folder to the repository root (not the containing folder). If the older version is already uploaded, overwrite the matching files and add `CNAME`.
4. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/(root)`, then save.
5. Under **Custom domain**, enter `skegsmithmarine.com` and save. The repository already includes the matching `CNAME` file.
6. Configure the DNS records at Namecheap as shown below.
7. After DNS verification and certificate provisioning complete, enable **Enforce HTTPS** in Settings → Pages.

## Namecheap DNS records

In Namecheap, open **Domain List → Manage** next to `skegsmithmarine.com` → **Advanced DNS** → **Host Records**. Add the following four A records:

| Type | Host | Value |
|---|---|---|
| A Record | `@` | `185.199.108.153` |
| A Record | `@` | `185.199.109.153` |
| A Record | `@` | `185.199.110.153` |
| A Record | `@` | `185.199.111.153` |

Add this CNAME record for `www`:

| Type | Host | Value |
|---|---|---|
| CNAME Record | `www` | `skegsmithmarine.github.io` |

Remove conflicting existing website A/AAAA/CNAME/URL Redirect records for `@` or `www` if they point elsewhere. Do **not** remove MX, TXT, SPF, DKIM or DMARC records used for email. If the domain uses custom nameservers rather than Namecheap BasicDNS/PremiumDNS/FreeDNS, create these records at the DNS provider those nameservers point to instead.

## Domain verification (recommended)

In GitHub account settings, open **Pages** and add `skegsmithmarine.com` under verified domains. GitHub will provide a unique TXT record. Add that exact TXT record in Namecheap Advanced DNS, wait for it to resolve, then click Verify in GitHub. Do not make up the TXT value.

If Google Search Console is used, it may provide another unique TXT verification record. Keep both verification TXT records.

## Final URLs

- Main site: https://skegsmithmarine.com/
- WWW: https://www.skegsmithmarine.com/ (should redirect to the primary domain after DNS and Pages configuration)
- Sitemap: https://skegsmithmarine.com/sitemap.xml
- Robots: https://skegsmithmarine.com/robots.txt
- LLMs overview: https://skegsmithmarine.com/llms.txt

## Important contact-form limitation

The contact form validates fields in the browser, then opens the visitor's default email application with a message addressed to `info@skegsmithmarine.com`. It does not submit to a database or send messages in the background. A visitor must have an email app configured and press Send. For direct web submissions and server-side spam protection, connect a form service or add a backend endpoint before launch.

## Before announcing the website

- [ ] Confirm Home, About Us and Contact Us work on desktop and mobile.
- [ ] Confirm all images and styles load.
- [ ] Test the phone and email links.
- [ ] Test the contact form hand-off.
- [ ] Confirm `https://skegsmithmarine.com/robots.txt`, `/sitemap.xml` and `/llms.txt` load.
- [ ] Enable Enforce HTTPS after GitHub makes it available.
- [ ] Add the domain to Google Search Console and submit `sitemap.xml`.

## Updating the website

Edit the relevant files locally, then upload the changed files to the `main` branch. GitHub Pages will publish the update automatically after its deployment completes.

## Sales inventory and internal detail pages

The homepage displays four featured outboard listings. Each “View full listing” link opens a detail page on the Skegsmith Marine domain:

- `listings/yamaha-150-2023.html`
- `listings/suzuki-250-2021.html`
- `listings/yamaha-200-2022.html`
- `listings/twin-suzuki-250-2019.html`

Each detail page provides a seller-supplied description, a specification table, a notice to verify current price/condition/availability, and an enquiry link to the Skegsmith Marine contact page. The contact form opens the visitor's email application; the visitor must send the prepared email.

## Inventory product photographs

The homepage cards and all four internal product pages use the photographs supplied in the `real images.zip` upload. The images are stored locally in `assets/images/products/`, so the site no longer depends on third-party image hosts for inventory photos. The supplied image files are preserved as JPEGs and displayed with responsive sizing; listing detail pages use `object-fit: contain` so the full supplied photo remains visible.

The Yamaha 150 image file supplied was named `2023 Yamaha F150XB.jpg`, while the corresponding website listing is titled `2023 Yamaha F150LC`. Confirm the suffix/model designation is correct for this particular listing before publishing.


## SEO, local search and AI discovery updates

The site includes page-specific titles and descriptions, canonical URLs, social metadata, structured business information, a sitemap, `robots.txt` and `llms.txt`. The main search phrases are used in natural page copy and metadata:

- Skegsmith Outboard
- Skegsmith Missouri
- Skegsmith Marine

The official business name remains **Skegsmith Marine**. The other two phrases are treated as search terms, not separate business names.

The Contact Us page now includes the supplied Google Maps embed. The same map-pin coordinates are included as `GeoCoordinates` in the business structured data. The published business address is 630 George St #620, Marshfield, MO 65706, USA. Opening hours and service radius are not published because they have not been supplied as verified details.

## After publishing these changes

1. Confirm the custom domain and HTTPS work.
2. Open `https://skegsmithmarine.com/contact.html` and check that the Google Map loads on desktop and mobile.
3. Open `https://skegsmithmarine.com/robots.txt`, `/sitemap.xml` and `/llms.txt`.
4. In Google Search Console, inspect the homepage and Contact Us URL, then submit or resubmit `/sitemap.xml`.
5. In Google Business Profile, verify that the business name, map pin, phone number, website URL and primary category match the real-world listing. Keep the business name as its genuine public-facing name; do not add keywords to the GBP name unless they are part of the actual business name.

An embedded map can help visitors confirm the location and can reinforce location context, but it does not by itself guarantee improved Google rankings. Local visibility also depends on a complete and verified Business Profile, relevance, distance, prominence, accurate business details and genuine customer reviews.
