# Fiorente Advisory website audit — 14-12-2026

Site: https://fiorenteadvisory.com.au (GitHub Pages, repo `dfraser74/fiorente`, deploys from `main`).
Note: folders starting with `_` are not published by GitHub Pages (Jekyll), so this file stays private to the repo.

## Baseline (live site, Lighthouse 12, 14-12-2026)

| Page | Device | Performance | Accessibility | Best practice | SEO | LCP | Page weight |
|---|---|---|---|---|---|---|---|
| Home | Mobile | 66 | 85 | 100 | 83 | 16.6 s | 5.7 MB |
| Home | Desktop | 77 | 77 | 100 | 83 | 4.7 s | 9.8 MB |
| About Us | Mobile | 69 | 84 | 100 | 92 | 7.9 s | 1.8 MB |
| Services | Mobile | 69 | 84 | 100 | 92 | 9.4 s | 2.5 MB |

Lab scores vary run to run by a few points; LCP and page weight are the numbers to track.

## Changes made this month (December 2026)

Before/after test on identical local servers (mobile, homepage): LCP 23.0 s → 5.8 s; page weight 5.6 MB → 1.1 MB. Services page: LCP 11.7 s → 6.4 s, 2.5 MB → 1.3 MB.

1. **Images:** recompressed 17 oversized WebP images (same filenames, max 1920 px wide). 13.1 MB → 1.1 MB in total, no visible quality loss. The homepage hero alone went from 2.2 MB to 95 KB.
2. **Page titles:** replaced generic titles ("Home", "Services") with descriptive, locally targeted ones (see decisions below).
3. **Social sharing / canonical:** added canonical URLs, Open Graph title, description, URL and locale; made share-image URLs absolute so LinkedIn and Facebook previews work.
4. **Structured data:** added `FinancialService` schema (name, address, phone, email, socials) to the homepage for Google local results.
5. **404 page:** added `404.html`. Previously, missing pages showed GitHub's generic "Page not found" page. Error pages are now `noindex`.
6. **Sitemap and robots:** removed duplicate `index.html` and error pages from the sitemap, added `lastmod`, and referenced the sitemap in `robots.txt`.
7. **Accessibility:** added labels to icon-only links (social, phone, email, map, arrows, service cards, back-to-top); removed an empty privacy-policy link; added `rel="noopener"` to new-tab links.
8. **Accuracy:** privacy page description named the old licensee (Millennium3); now names Centrepoint Alliance, matching the rest of the site.
9. **Clean-up:** removed `.htaccess` (GitHub Pages ignores it, and it contradicted the live redirect by forcing `www`) and photos of a former staff member that were still publicly reachable.

## Decisions received (Dave, 14-12-2026) and applied

- **Departed advisers:** removed Jodie Maguire's FSG button from every page and deleted the FSG PDFs for Jodie Maguire, Natalie Williams and Joel Townsend, plus Joel's adviser profile guide and Jodie's unused photo.
- **Superseded FSGs:** deleted 8 older Ash Dowie and Tim Renouf FSGs (2022–2024). Only the current FSGs (Ash 2/6-Dec-2024, Tim 2-Dec/27-Nov-2024) and the FSG brochure remain. Note: the repository is public, so deleted files remain in its Git history.
- **Map link:** every map link (header pin, header address, footer) now points to the Fiorente Advisory Google Business listing. The two old goo.gl short links are gone.
- **Search terms:** page titles now include local terms ("financial adviser", "Birtinya", "Sunshine Coast"), e.g. "Financial Adviser Birtinya, Sunshine Coast | Fiorente Advisory".

## Still open

1. **"$17.5 billion in lost superannuation"** (homepage and Insights meta descriptions). Verify against the current ATO figure or remove. [UNCERTAIN] — not checked.
2. **Old FSGs in Git history:** removed from the website, but still reachable in the public repository's history. The repository stays public because GitHub Free cannot publish Pages from a private repository. Raise with Ash in the January report.

## Scheduled for January 2027

- **How We Work breadcrumb:** change "Home > About You" to "Home > How We Work" on the How We Work page, and point the second link to the How We Work page instead of About You (`how-we-work.html`, line 152).

## Next quick wins (January–February 2027)

- Headings: most pages have no H1, and the homepage has two. Add one H1 per page.
- Replace generic "LEARN MORE" link text with descriptive text.
- Colour contrast: white text on the green buttons fails WCAG AA. Darken the green slightly.
- Unique meta descriptions: Home and Insights share one.
- Analytics: Google Analytics loads before the cookie banner is accepted. Decide whether to defer it until consent.
- Search Console: confirm the property is verified (two Google verification files exist) and submit the new sitemap.

## Migration plan: Mobirise → plain HTML, CSS and JS

Important: **do not republish from Mobirise again.** It would overwrite every hand edit made in this repo.

| Step | Work | Benefit |
|---|---|---|
| 1 | Write a README: structure, how to edit, how deploy works (GitHub Pages, `CNAME`, `main`) | Handover-ready |
| 2 | Replace Mobirise JS plugins (lazy-load shim, jarallax parallax, YouTube/Vimeo players, smooth-scroll, dropdown, cookie alert) with native `loading="lazy"`, CSS and one small `site.js` | Less JS, faster first paint |
| 3 | Replace the four icon fonts (Mobirise ×3, icon54, Font Awesome, Socicon) with inline SVG | Removes ~400 KB of fonts |
| 4 | Rewrite `mbr-additional.css` (420 KB, ~80% unused) into one readable `site.css` with plain class names instead of `cid-*` IDs | Maintainable styling |
| 5 | Decide whether Bootstrap's grid stays or is replaced with CSS Grid/Flexbox | Fewer dependencies |
| 6 | Standardise the shared header and footer across all pages, and add width/height to images to stop layout shift | Consistency, CLS |

Do one step per month, test each page before merging, and keep before/after Lighthouse numbers in this folder.
