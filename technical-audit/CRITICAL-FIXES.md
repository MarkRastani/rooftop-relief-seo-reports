# Critical SEO Fixes — Rooftop Relief
## Priority Order (Do These First)

**Correct NAP:**
- Name: Rooftop Relief
- Address: 1387 State Route 28, Loveland, OH 45140
- Phone: (513) 848-5343

**Old/Wrong Address to Find and Replace:**
- 6975 S State Route 123, Morrow, OH 45152

---

## CRITICAL PRIORITY 1: NAP Inconsistency

**Why it matters:** Google cross-references your business address across dozens of sources. Mismatched addresses split your local authority and can suppress your Google Business Profile ranking in the Map Pack.

### Directories to Audit and Correct (check each manually)

| Directory | URL to Check | Status | Notes |
|-----------|-------------|--------|-------|
| Google Business Profile | business.google.com | [ ] | Primary — must match exactly |
| BBB | bbb.org | [ ] | Already accredited — update if wrong |
| Angi (Angie's List) | angi.com | [ ] | |
| HomeAdvisor | homeadvisor.com | [ ] | Same company as Angi |
| Yelp | yelp.com | [ ] | |
| Houzz | houzz.com | [ ] | |
| Thumbtack | thumbtack.com | [ ] | |
| Facebook Business | facebook.com | [ ] | |
| Nextdoor | nextdoor.com | [ ] | |
| Yellow Pages (YP.com) | yp.com | [ ] | |
| Bing Places | bingplaces.com | [ ] | |
| Apple Maps | mapsconnect.apple.com | [ ] | |
| Foursquare | foursquare.com | [ ] | Feeds many other directories |
| Manta | manta.com | [ ] | |
| Superpages | superpages.com | [ ] | |
| BuildZoom | buildzoom.com | [ ] | Contractor-specific |
| Houzz | houzz.com | [ ] | |
| Networx | networx.com | [ ] | |
| Porch | porch.com | [ ] | |
| Website footer | rooftoprelief.com | [ ] | Verify correct address shown |
| Website contact page | rooftoprelief.com/contact-us | [ ] | |

### How to Find Other Inconsistent Citations
Search Google for:
- `"6975 S State Route 123" rooftop relief`
- `"Morrow, OH" rooftop relief`
- `rooftop relief roofing loveland ohio` — scan every result for old address

---

## PRIORITY 2: Duplicate Meta Descriptions

Every page currently shares: *"Rooftop Relief is a trusted roofing company in Cincinnati, OH offering roof repair, replacement, and storm damage services."*

### Fix Required for Each Page

| Page | Current Meta | Target Keyword | New Meta Description (Draft) |
|------|-------------|----------------|------------------------------|
| Homepage | DUPLICATE | roofing company loveland ohio | Rooftop Relief is Loveland's top-rated roofing contractor. Residential roof replacement, repair & storm damage. Owens Corning Platinum Preferred. Free estimates — (513) 848-5343. |
| /roof-replacement | DUPLICATE | roof replacement loveland ohio cincinnati | Expert roof replacement in Cincinnati & Loveland, OH. 750+ roofs replaced. Owens Corning Platinum Preferred contractor. Get your free estimate today. |
| /roof-repair | DUPLICATE | roof repair cincinnati ohio | Fast, reliable roof repair in Cincinnati & Loveland, OH. Storm damage, leaks, missing shingles. 4.9 stars, 95+ reviews. Call (513) 848-5343. |
| /storm-damage-roofing | DUPLICATE | storm damage roof repair cincinnati | Storm damage to your roof? Rooftop Relief handles insurance claims for Cincinnati homeowners. Free inspection. 4.9 stars. Call now. |
| /emergency-roof-repair | DUPLICATE | emergency roof repair cincinnati | 24/7 emergency roof repair in Cincinnati & Loveland, OH. Rooftop Relief responds fast to protect your home. Call (513) 848-5343. |
| /commercial-roofing | DUPLICATE | commercial roofing cincinnati ohio | Commercial roofing services in Cincinnati, OH. Flat roofs, TPO, EPDM, and more. Rooftop Relief — trusted by local businesses. Free quote. |
| /gutters | DUPLICATE | gutter replacement loveland ohio cincinnati | Gutter installation & replacement in Cincinnati & Loveland, OH. Seamless gutters, guards, and downspouts. Free estimate from Rooftop Relief. |
| /siding-services | DUPLICATE | siding installation cincinnati ohio | Siding replacement in Cincinnati & Loveland, OH. Vinyl, fiber cement, and more. Rooftop Relief — Owens Corning preferred. Free estimate. |
| /soffit-fascia-trim | DUPLICATE | soffit fascia repair cincinnati | Soffit, fascia & trim repair and replacement in Cincinnati, OH. Rooftop Relief handles the full exterior. Get a free quote today. |
| /metal-roofing | DUPLICATE | metal roofing cincinnati ohio | Metal roofing installation in Cincinnati & Loveland, OH. Durable, energy-efficient options. Rooftop Relief — 750+ roofs replaced. Free estimate. |
| /flat-roofing | DUPLICATE | flat roofing cincinnati commercial | Flat roof installation & repair in Cincinnati, OH. TPO, EPDM, modified bitumen. Rooftop Relief commercial roofing experts. Free quote. |
| /roof-inspections | DUPLICATE | roof inspection loveland ohio | Professional roof inspections in Loveland & Cincinnati, OH. Insurance claims, pre-sale, annual checkups. Rooftop Relief — 4.9 stars. Book now. |
| /financing | DUPLICATE | roofing financing cincinnati ohio | Roof replacement financing options in Cincinnati, OH. Flexible payment plans from Rooftop Relief. No job too big. Get started today. |
| /instant-roof-quote | DUPLICATE | instant roof quote cincinnati | Get an instant roof replacement quote from Rooftop Relief. Serving Cincinnati & Loveland, OH. Owens Corning Platinum Preferred. |
| /about-us | DUPLICATE | about rooftop relief loveland ohio | Rooftop Relief is a family-owned roofing company based in Loveland, OH. 750+ roofs replaced, 4.9 stars, Owens Corning Platinum Preferred contractor. |
| /reviews | DUPLICATE | rooftop relief reviews cincinnati | See what 95+ homeowners say about Rooftop Relief. 4.9 Google rating. Serving Cincinnati & Loveland, OH. Read reviews and get your free estimate. |
| /contact-us | DUPLICATE | contact rooftop relief loveland ohio | Contact Rooftop Relief in Loveland, OH. Call (513) 848-5343 or fill out our form. Serving Cincinnati & surrounding areas. Free estimates available. |

---

## PRIORITY 3: SPA/React Crawling

**Issue:** Lovable CMS generates a React Single Page Application. Googlebot may not fully render JavaScript-dependent content.

### Tests to Run
1. **Google Search Console > URL Inspection**
   - Test 3-4 key pages (homepage, /roof-replacement, a location page)
   - Click "Test Live URL" — does Google see your full content?
   - If the rendered HTML is missing content, you have a crawl problem

2. **View Page Source vs Inspect Element**
   - Right-click > View Page Source on your homepage
   - If the source is mostly empty `<div id="root"></div>` with no text content, Google can't read it
   - Fix: Lovable should support SSR (Server Side Rendering) or SSG (Static Site Generation)

3. **Check sitemap.xml**
   - Visit: https://www.rooftoprelief.com/sitemap.xml
   - Does it exist and list all pages?
   - If not, generate one and submit to Search Console

4. **Check robots.txt**
   - Visit: https://www.rooftoprelief.com/robots.txt
   - Ensure nothing is accidentally blocked

### If SPA Crawling Is Broken
Contact Lovable support and ask: "Does our site use server-side rendering (SSR) or pre-rendering for SEO? How do I verify Google is indexing full page content?"

---

## PRIORITY 4: Thin Location Pages

Current 10 location pages likely have minimal unique content. Each needs:
- 600-900 words of unique content
- Local references (neighborhoods, landmarks, zip codes)
- Service-specific info for that area
- Embedded Google Map of the area
- Local FAQs
- Recent project mentions (if available)

See content calendar for expansion plan.

---

## Quick Wins Checklist (Can Do This Week)

- [ ] Fix address on all website pages to: 1387 State Route 28, Loveland, OH 45140
- [ ] Update Google Business Profile address if wrong
- [ ] Submit sitemap.xml to Search Console (if not done)
- [ ] Run URL Inspection on homepage in Search Console
- [ ] Add unique meta description to homepage (highest priority page)
- [ ] Add phone number click-to-call in mobile header if not present
- [ ] Verify all 15+ service/location pages are indexed in GSC Coverage report
