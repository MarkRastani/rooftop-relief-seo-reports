# Technical SEO Audit — Rooftop Relief (rooftoprelief.com)

**Platform:** Lovable CMS
**Last Audited:** 2026-03-07

## Core Web Vitals (Check via PageSpeed Insights)
- [ ] LCP (Largest Contentful Paint) < 2.5s — mobile and desktop
- [ ] INP (Interaction to Next Paint) < 200ms
- [ ] CLS (Cumulative Layout Shift) < 0.1
- [ ] FCP (First Contentful Paint) < 1.8s

## Crawlability & Indexing
- [ ] robots.txt exists and is not blocking important pages
- [ ] XML sitemap exists and submitted to Search Console
- [ ] All money pages are indexed (check: site:rooftoprelief.com in Google)
- [ ] No important pages blocked with noindex
- [ ] Canonical tags correct on all pages (no self-referencing duplicates)
- [ ] No redirect chains (A > B > C — flatten to A > C)
- [ ] 404s identified and fixed or redirected

## On-Page SEO
- [ ] Each page has unique, keyword-optimized title tag (50-60 chars)
- [ ] Each page has unique meta description (150-160 chars) with CTA
- [ ] H1 on every page — one H1, includes primary keyword
- [ ] H2/H3 hierarchy is logical and keyword-rich
- [ ] Images have descriptive alt text
- [ ] Images are compressed (WebP format preferred)
- [ ] Internal links from blog posts to service pages
- [ ] CTA (call/estimate button) above the fold on every service page

## Schema Markup
- [ ] LocalBusiness schema on homepage (name, address, phone, hours, geo)
- [ ] Service schema on each service page
- [ ] FAQPage schema on FAQ sections
- [ ] Review/AggregateRating schema (only if reviews are on-page)
- [ ] BreadcrumbList schema

## Mobile
- [ ] Site fully responsive on mobile
- [ ] Click-to-call phone number prominent on mobile header
- [ ] No horizontal scroll on mobile
- [ ] Font size readable on mobile (min 16px)

## Local SEO
- [ ] NAP (Name, Address, Phone) consistent across site and all directories
- [ ] Google Business Profile claimed and complete
  - [ ] All service categories added
  - [ ] Photos: exterior, crew, completed jobs, logo
  - [ ] Business description keyword-rich
  - [ ] Q&A section populated
  - [ ] Posts published at least weekly
- [ ] Embedded Google Map on contact page
- [ ] Address in footer with schema markup

## Content
- [ ] Dedicated page for each core service:
  - [ ] /roof-replacement (or equivalent)
  - [ ] /commercial-roofing
  - [ ] /gutters
  - [ ] /siding
  - [ ] /soffit-fascia
- [ ] Suburb/city landing pages (see keyword list)
- [ ] Blog with at least 6 published posts targeting informational keywords
- [ ] About page with owner photo, story, years in business

## Speed Optimizations
- [ ] Images lazy-loaded
- [ ] CSS/JS minified
- [ ] Browser caching enabled
- [ ] CDN in use (Cloudflare recommended)
- [ ] No render-blocking resources

## Security
- [ ] HTTPS (SSL) on all pages — no mixed content warnings
- [ ] HSTS header set

## Tools to Run
- [ ] Google PageSpeed Insights (mobile + desktop)
- [ ] Google Search Console — Coverage report, Core Web Vitals, Manual Actions
- [ ] Screaming Frog (free up to 500 URLs) — full crawl
- [ ] ahrefs or Semrush — backlink audit, broken links
- [ ] schema.org validator — test structured data
