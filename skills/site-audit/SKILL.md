---
name: site-audit
description: Audit any website for SEO, speed, mobile, accessibility, security headers and conversion problems, and produce a prioritized fix list (and a client-ready report). Use when the user says "audit", "why isn't my site ranking", "check this website", "/site-audit", or wants a free audit to win a client.
---

# Site Audit

Find the 10 problems that cost the most traffic or sales, explain them simply, and say exactly how to fix each.

## 1. Collect (no login needed)
For the URL (and up to 5 key pages: home, product/service, pricing, contact, one blog post):
- Fetch HTML and headers (`curl -sSL -D -` or the available fetch tool). Note status codes, redirects, final URL, HTTPS, response time.
- `robots.txt`, `sitemap.xml`, canonical tags, `hreflang`.
- Per page: `<title>` (length), meta description, H1 count, heading order, word count, images without `alt`, internal/external links, broken links (HEAD each link, report 4xx/5xx).
- Structured data (JSON-LD types), Open Graph/Twitter tags, favicon, `lang`.
- Performance: page weight, number of requests, render-blocking CSS/JS, image formats/sizes, caching headers, compression. If Lighthouse/PageSpeed CLI is available (`npx lighthouse <url> --output=json --quiet --chrome-flags="--headless"`), run it for mobile and use its numbers; otherwise estimate from the HTML and say so.
- Mobile: viewport meta, tap-target and font sizes from CSS where obvious.
- Security headers: HSTS, CSP, X-Content-Type-Options, Referrer-Policy, mixed content.
- Conversion: is there one clear CTA above the fold? contact/booking reachable in 1 click? trust signals? form length?

## 2. Prioritize
Score each finding Impact (1–3) × Effort (1–3, lower is easier). Sort by impact desc, effort asc. Keep the top 10; group the rest as "nice to have".

## 3. Write `audit/<domain>-audit.md`
- 5-line summary a non-technical owner understands, with an overall grade (A–F) per area: SEO, Speed, Mobile, Accessibility, Security, Conversion
- Top 10 fixes: what's wrong → why it matters (traffic/sales) → exact fix (code snippet or setting) → effort
- Evidence: the measured values, so the client can verify
- "Quick wins this week" (≤ 5 items under 1 hour each)

Optionally also `audit/<domain>-audit.html` — the same report styled for sending to a client (one file, print-friendly).

## Rules
- Measure, don't guess. When something can't be measured, label it "estimated".
- Be fair: mention 2–3 things the site does well.
- Don't hammer the server: sequential requests, small pauses, respect robots.txt for crawling beyond the pages listed.
