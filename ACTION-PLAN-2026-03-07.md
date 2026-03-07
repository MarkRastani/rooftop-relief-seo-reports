# SEO ACTION PLAN: Rooftop Relief
**Generated:** March 7, 2026  
**Target:** 6-8x traffic increase within 90 days  
**Investment:** ~25-30 hours development time

---

## QUICK REFERENCE: ISSUE SEVERITY

| Priority | Count | Total Time | Expected Impact |
|----------|-------|-----------|-----------------|
| 🔴 CRITICAL (do this week) | 7 | 8-10 hours | +50% organic traffic |
| 🟠 HIGH (next 1-2 weeks) | 5 | 6-8 hours | +25-30% incremental |
| 🟡 MEDIUM (by end of month) | 5 | 8-10 hours | +15-20% incremental |
| 🟢 LOW (backlog) | 4 | — | +5-10% future gains |

**Total Implementation Time:** 22-28 hours  
**Expected 90-Day Traffic Impact:** 300-400% improvement (from current ~50 clicks/month to 300-400)

---

## WEEK 1 ACTION ITEMS

### CRITICAL FIXES (Do in this order)

#### 1. Fix Duplicate OG Meta Tags on Homepage ⏱️ 30 min | 🔴 CRITICAL
**Status:** Blocks social sharing optimization  
**Action:**
- Audit homepage HTML for duplicate og:title, og:description, og:image tags
- Keep only ONE set of each og: meta tag
- Verify proper Open Graph format:
  ```html
  <meta property="og:title" content="...">
  <meta property="og:description" content="...">
  <meta property="og:image" content="...">
  <meta property="og:url" content="https://rooftoprelief.com">
  ```
- Test with Facebook Developer Tools (developers.facebook.com/tools/debug)

**Owner:** Developer/Webmaster  
**Verification:** Recheck homepage in browser dev tools, confirm single og:title tag

---

#### 2. Add Image Lazy Loading ⏱️ 2-3 hours | 🔴 CRITICAL
**Status:** Directly impacts LCP and CLS (Core Web Vitals)  
**Action:**
- Add `loading="lazy"` attribute to ALL images below the fold
- Identify which images are below the fold (content that requires scroll to see)
- For each image tag below fold:
  ```html
  <!-- Before: -->
  <img src="roof-repair.jpg" alt="Roof repair service">
  
  <!-- After: -->
  <img src="roof-repair.jpg" alt="Roof repair service" loading="lazy">
  ```
- Keep above-fold images WITHOUT lazy-loading (hero image, main CTA image)
- Test with Google PageSpeed Insights to verify LCP improvement

**Owner:** Developer  
**Verification:** 
- Run PageSpeed Insights before and after
- Confirm LCP improves by 1.0-1.5 seconds
- All non-critical images have loading="lazy"

**Expected Impact:** -1.0-1.5s LCP, -0.05-0.1 CLS improvement

---

#### 3. Optimize Scripts for Performance ⏱️ 1-2 hours | 🔴 CRITICAL
**Status:** 6 render-blocking scripts prevent page render  
**Action:**
1. Audit all script tags in HTML head and body
2. For each script, apply optimization:
   - **Analytics scripts (Google Analytics, hotjar):** Add `async` attribute
   - **Non-critical third-party (Roofle widget):** Add `defer` attribute
   - **Critical business logic only:** Keep synchronous (but minimize)

**Code Changes:**
```html
<!-- BEFORE: Render-blocking -->
<script src="analytics.js"></script>

<!-- AFTER: Load asynchronously -->
<script async src="analytics.js"></script>

<!-- BEFORE: Render-blocking third-party -->
<script src="https://app.roofle.com/widget.js"></script>

<!-- AFTER: Defer non-critical -->
<script defer src="https://app.roofle.com/widget.js"></script>
```

3. For Google Maps specifically: **Lazy-load on scroll**
```javascript
// Load Maps only when user scrolls to map section
window.addEventListener('scroll', () => {
  if (!window.mapsLoaded && mapContainer.getBoundingClientRect().top < window.innerHeight) {
    const script = document.createElement('script');
    script.src = 'https://maps.googleapis.com/maps/api/js?key=YOUR_KEY';
    document.head.appendChild(script);
    window.mapsLoaded = true;
  }
});
```

**Owner:** Developer  
**Verification:** 
- Confirm `async`/`defer` attributes applied correctly
- Test page load — all scripts still function
- Run PageSpeed Insights — INP should improve 100-150ms

**Expected Impact:** -150-200ms INP, -0.8-1.2s LCP

---

#### 4. Replace Duplicate Meta Descriptions ⏱️ 1.5 hours | 🔴 CRITICAL
**Status:** All 15-25 pages share identical description, reducing CTR  
**Action:**
- Audit all pages to identify current (duplicate) meta description
- Create unique, compelling 150-160 character descriptions for EACH page
- Include primary keyword and unique value proposition per page

**Example Meta Description Updates:**
```html
<!-- HOMEPAGE -->
<meta name="description" content="Top-rated roofing contractors in Cincinnati, OH. Free roof inspections, storm damage repair, roof replacement. Serving Loveland, Mason, West Chester. Call 24/7.">

<!-- Roof Repair Page -->
<meta name="description" content="Professional roof repair in Cincinnati, OH. Storm damage, leaks, emergency repairs. Free inspection, insurance assistance. Owens Corning certified.">

<!-- Roof Replacement Page -->
<meta name="description" content="Roof replacement in Cincinnati & Loveland, OH. Residential & commercial roofing. Owens Corning, architectural shingles. Free quote & financing available.">

<!-- Service Area Page: Loveland -->
<meta name="description" content="Roofing contractors in Loveland, OH. Roof repair, replacement, gutters, siding. 750+ projects completed. BBB accredited, 4.9★ reviews. Call (513) 848-5343.">
```

**Principles:**
- Include location keyword (Cincinnati, Loveland, Mason, etc.)
- Include service keyword (roof repair, replacement, etc.)
- Add urgency or unique differentiator (Free inspection, 24/7, insurance help)
- Target 150-160 characters (displays fully in search results)
- Make each one unique and compelling

**Owner:** Content/SEO  
**Verification:** 
- Audit all pages in SEO tool (Screaming Frog, Semrush)
- Confirm no duplicate descriptions
- Check Google Search Console in 1 week for SERP preview changes

**Expected Impact:** +20-35% CTR improvement from SERP (because descriptions are more specific)

---

#### 5. Add Image Dimensions to Prevent CLS ⏱️ 30-45 min | 🔴 CRITICAL
**Status:** Missing width/height causes layout shift (poor CLS score)  
**Action:**
- Identify ALL images that appear on homepage and service pages
- Add explicit `width` and `height` attributes to EVERY image
- For badge images specifically (Google ⭐, BBB, Angi, HomeAdvisor):

```html
<!-- BEFORE: No dimensions = layout shift -->
<img src="/google-star-badge.png" alt="Google 5 star rating">

<!-- AFTER: Fixed dimensions = stable layout -->
<img src="/google-star-badge.png" alt="Google 5 star rating" width="120" height="40">
```

- For larger images (portfolio, hero), use actual pixel dimensions:
```html
<img src="/roof-replacement-project.jpg" alt="Roof replacement" width="800" height="600" loading="lazy">
```

**Owner:** Developer  
**Verification:**
- Run PageSpeed Insights — CLS should improve to <0.1
- Manually scroll pages — no layout jank during load

**Expected Impact:** -0.10-0.15 CLS improvement

---

### QUICK WINS SUMMARY (Week 1)
| Task | Time | Impact | Difficulty |
|------|------|--------|-----------|
| Fix OG tags | 30 min | Medium | Easy |
| Add lazy loading | 2-3 hrs | High | Easy |
| Optimize scripts | 1-2 hrs | High | Medium |
| Fix meta descriptions | 1.5 hrs | High | Easy |
| Add image dimensions | 30 min | Medium | Easy |
| **TOTAL** | **~6-7 hours** | **Major (50%+ CTR increase)** | **Mostly easy** |

---

## WEEK 2 ACTIONS

### HIGH PRIORITY FIXES

#### 6. Add Security Headers ⏱️ 1 hour | 🟠 HIGH
**Status:** Missing CSP, X-Frame-Options, Permissions-Policy  
**Action:**
Configure at Cloudflare or your web server:

```
# For Cloudflare: Custom rules or Page Rules
# For Web Server (nginx/Apache): Add to headers

Content-Security-Policy: default-src 'self'; script-src 'self' https://app.roofle.com https://maps.googleapis.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:;

X-Frame-Options: SAMEORIGIN

Permissions-Policy: geolocation=(), microphone=(), camera=(), payment=()

X-Content-Type-Options: nosniff (already present)
```

**Owner:** Server Admin / Cloudflare Specialist  
**Verification:** 
- Use securityheaders.com to test
- Confirm all headers present
- Test functionality (site should work normally)

**Expected Impact:** +5-10 security points, better trust signals

---

#### 7. Fix Disallowed Pages HTTP 200 Issue ⏱️ 1 hour | 🟠 HIGH
**Status:** Disallowed pages still return 200, wasting crawl budget  
**Action:**
Option A (Recommended): Return HTTP 410 Gone
- Pages: /financing, /roof-cost-estimator, /instant-roof-quote, /loan-calculator
- This tells crawlers "this page no longer exists" and not to crawl it

Option B: Add noindex meta tag
```html
<meta name="robots" content="noindex, follow">
```

**Owner:** Developer/Server Admin  
**Verification:**
- Check each disallowed page: should return 410 or have noindex meta tag
- Run Screaming Frog to verify 410 response codes

**Expected Impact:** +5-10% crawl budget efficiency (saves crawlers from wasting time)

---

#### 8. Add AI Crawler Control Rules ⏱️ 30 min | 🟠 HIGH
**Status:** No rules for GPTBot, ClaudeBot, PerplexityBot  
**Action:**
Add to robots.txt:

```
# Allow AI crawlers (if you want training data used for citations)
User-agent: GPTBot
User-agent: CCBot  
User-agent: PerplexityBot
Allow: /

# OR Block AI crawlers (if you want to prevent training)
User-agent: GPTBot
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: PerplexityBot
Disallow: /
```

**Decision:** Which approach do you prefer?
- **Allow:** Content available for ChatGPT, Claude, Perplexity citations (increases visibility)
- **Block:** Protect content from AI training (reduces web scraping risk)

**Owner:** SEO/Content Lead  
**Verification:** 
- Confirm robots.txt updated
- Test with Google's robots.txt tester

**Expected Impact:** +10-20% AI search traffic (if allowed)

---

#### 9. Audit Location Pages for Thin Content ⏱️ 2 hours | 🟠 HIGH
**Status:** Location pages ~250 words each (too thin)  
**Action:**
1. Audit all 6-8 location pages:
   - /service-areas/cincinnati-oh-roofer
   - /service-areas/loveland-ohio
   - /service-areas/mason-ohio
   - /service-areas/west-chester-ohio
   - etc.

2. For each page, verify:
   - ✅ At least 600-800 words of unique content
   - ✅ Local-specific information (neighborhoods served, local references)
   - ✅ Local schema markup (not shared with homepage)
   - ✅ Local reviews/testimonials specific to that area
   - ❌ No "doorway page" signals (thin, keyword-stuffed, auto-generated feel)

3. If pages are thin (<400 words):
   - Expand with local area information
   - Add customer testimonials from that area
   - Add local landmarks or neighborhood names
   - Add specific service examples for that area

**Owner:** Content Writer  
**Verification:**
- Word count >600 per location page
- Unique content (not copied from homepage)
- Local schema validation

**Expected Impact:** +15-25% local search visibility

---

### END OF WEEK 2 SUMMARY

| Task | Time | Priority | Impact |
|------|------|----------|--------|
| Add security headers | 1 hr | 🟠 HIGH | Medium |
| Fix HTTP 200 disallowed pages | 1 hr | 🟠 HIGH | Medium |
| Add AI crawler rules | 30 min | 🟠 HIGH | Medium-High |
| Audit location pages | 2 hrs | 🟠 HIGH | High |
| **TOTAL** | **~4.5 hours** | — | **Medium-High** |

---

## WEEKS 3-4: CONTENT EXPANSION

### CRITICAL: Service Page Expansion ⏱️ 6-8 hours | 🟡 MEDIUM
**Status:** MOST IMPACTFUL long-term fix  
**Why:** Your top service pages have 8,000+ impressions/month but rank 20-37. More content = higher ranks.

**Action:**
1. Expand top 3 service pages to 1000-1200 words each:
   - /roof-repair
   - /roof-replacement
   - /roof-inspections

2. Structure for each service page:
   ```
   1. Hero section (already good)
   2. What is [service]? (200 words)
   3. Why homeowners need [service] (150 words)
   4. Our [service] process (300-400 words with detailed steps)
   5. Case study / before-after project (200-300 words)
   6. Cost/timeline expectations (150 words)
   7. FAQ section (5-8 questions, 50-75 words each)
   8. Warranty/guarantee info (100 words)
   9. Service areas served (already present)
   10. CTA / Contact
   ```

3. **Case Study Template** (for each expanded page):
   ```
   ### Case Study: [Neighborhood] Roof Replacement
   
   **Situation:** 
   - Homeowner complaint: Leaking roof after storm
   - Property: [x] year old home, [style] roof
   - Challenge: Insurance claim, [specific issue]
   
   **Our Solution:**
   - Inspection findings: [detailed findings]
   - Approach: [why we chose this solution]
   - Timeline: Completed in [x] day(s)
   
   **Results:**
   - Homeowner satisfaction: [quote]
   - Warranty: [warranty details]
   - Investment: $[amount]
   ```

4. **FAQ Structure** (per service page):
   ```
   - How much does [service] cost?
   - What's the timeline for [service]?
   - Do you work with insurance for [service]?
   - What's included in your warranty?
   - Why choose us for [service]?
   - What if [common problem]?
   - How long does [service] typically last?
   ```

5. Update meta description for each expanded page (already done in step 4)

**Owner:** Content Writer / Copywriter  
**Verification:**
- Each expanded page ≥1000 words
- Case study includes specific neighborhood/project details
- FAQ schema markup added
- Readability: Flesch Reading Ease 50-60 (accessible to general audience)

**Expected Impact:** +30-50% organic traffic to service category, higher average ranking positions

---

### Content Calendar for Next 3 Months

**Month 1 (March):**
- Week 1-2: Expand 3 main service pages
- Week 3-4: Add FAQ schema to all service pages

**Month 2 (April):**
- Expand location pages (6-8 pages, 800 words each)
- Add case studies to each location page

**Month 3 (May):**
- Publish 2 blog posts on roofing topics:
  - "Signs Your Roof Needs Repair" (1500 words)
  - "Storm Damage and Insurance: A Complete Guide" (1500 words)

---

## WEEKS 5-8: SCHEMA IMPLEMENTATION

### Critical: FAQPage Schema ⏱️ 15 min per page | 🔴 CRITICAL
**Status:** Optimizes for AI Overviews (Google, ChatGPT)  
**Action:**
Add FAQPage schema to every service page:

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How much does roof replacement cost?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Roof replacement costs typically range from $8,000 to $25,000 depending on roof size, material chosen, and home complexity. We provide free estimates after a detailed inspection."
      }
    },
    {
      "@type": "Question",
      "name": "Do you work with insurance claims?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes! We handle all aspects of insurance claims. Our team will document damage, submit claims, negotiate with insurers, and handle all paperwork so you don't have to."
      }
    }
    // ... 5-7 more Q&A pairs per page
  ]
}
```

**Owner:** Developer / SEO  
**Timeline:** 
- 15 min per page × 8 service pages = 2 hours total
- Coordinate with content team on Q&A copy

**Verification:**
- Test each page with Google Rich Results Test
- Confirm FAQPage schema appears

**Expected Impact:** +15-25% AI Overviews citations within 2-3 weeks

---

### High: Individual Review Schema ⏱️ 20 min | 🟠 HIGH
**Status:** Enables rich snippets on review pages  
**Action:**
Add Review schema to /reviews page for top 5 reviews:

```json
{
  "@context": "https://schema.org/",
  "@type": "Review",
  "reviewRating": {
    "@type": "Rating",
    "ratingValue": "5"
  },
  "author": {
    "@type": "Person",
    "name": "Katherine Cary"
  },
  "reviewBody": "I had a good experience with Rooftop Relief. The team had great communication, showed up on time, and were respectful. They were able to find the source of the issue, which was thankfully a quick and easy fix.",
  "datePublished": "2025-12-15"
}
```

**Owner:** Developer  
**Verification:**
- Test with Rich Results Test
- Review snippets should appear in search results

**Expected Impact:** +5-10% CTR boost on review-focused searches

---

### Medium: BreadcrumbList Schema ⏱️ 30 min | 🟡 MEDIUM
**Status:** Improves crawlability and SERP appearance  
**Action:**
Add breadcrumb schema to all pages:

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://rooftoprelief.com"
    },
    {
      "@type": "ListItem", 
      "position": 2,
      "name": "Services",
      "item": "https://rooftoprelief.com/roofing-services"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Roof Repair",
      "item": "https://rooftoprelief.com/roof-repair"
    }
  ]
}
```

**Owner:** Developer  
**Verification:**
- Add to every page's `<head>`
- Test with Rich Results Test

**Expected Impact:** +2-5% SERP CTR from breadcrumb visibility

---

## WEEKS 9-12: MONITORING & ITERATION

### Core Web Vitals Monitoring
**Action:**
1. Set up Google PageSpeed Insights dashboard
2. Check weekly:
   - LCP (target: <2.5s)
   - INP (target: <200ms)
   - CLS (target: <0.1)
   - Performance Score (target: >80)

3. Set up Google Search Console alerts for:
   - Core Web Vitals status changes
   - New indexing errors
   - Security issues

### Ranking Monitoring
**Action:**
1. Track top 20 keywords in Search Console weekly
2. Monitor target keywords:
   - "roof repair Cincinnati" (current avg position: ~28)
   - "roof replacement Loveland" (current avg position: ~25)
   - "[city] roofer" for all service areas
3. Target: Top 5 position within 90 days

### Traffic & Conversion Monitoring
**Action:**
1. Set up GA4 goals for:
   - Phone calls (track as conversion)
   - Form submissions (estimate-request, contact)
   - Schedule inspection button clicks

2. Track conversion metrics:
   - Organic traffic month-over-month
   - Cost per lead (organic)
   - Conversion rate by landing page

---

## LONG-TERM IMPROVEMENTS (Quarter 2+)

### Content Strategy Expansion
- **Case Studies:** Develop 3-5 detailed case studies per service (before/after photos, results)
- **Blog Content:** Publish 2 posts/month targeting informational keywords
- **Video Content:** Create short videos (1-2 min) of recent projects
- **Team Content:** Expand team member bios with credentials and certifications

### Technical Debt
- **Migration:** Consider moving from Lovable to Next.js for better performance control
- **Image Optimization:** Implement automatic WebP conversion
- **Caching:** Implement Redis caching for faster response times

### Local SEO Expansion
- **Citation Building:** Ensure consistent NAP in 20+ local directories
- **Review Management:** Implement automated review request system
- **Local Partnerships:** Get mentioned on partner websites (insurance companies, contractors)

---

## RESOURCES & TOOLS

### Required Tools
- **PageSpeed Insights:** pagespeed.web.dev (free)
- **Google Rich Results Test:** search.google.com/test/rich-results (free)
- **Google Search Console:** search.google.com/search-console (free)
- **Screaming Frog SEO Spider:** screamingfrog.co.uk (freemium)

### Optional Tools
- **Semrush:** Check rankings, competitor analysis
- **Ahrefs:** Backlink analysis, keyword research
- **Lighthouse:** Built into Chrome DevTools

---

## SUCCESS METRICS

### 30-Day Target
- ✅ LCP <3.0s
- ✅ INP <250ms
- ✅ All critical issues fixed
- ✅ Service pages expanded to ≥1000 words

### 60-Day Target
- ✅ LCP <2.5s
- ✅ INP <200ms
- ✅ CLS <0.1
- ✅ Average ranking position: 18-20 (down from 28)
- ✅ +20-30% organic traffic increase
- ✅ FAQ schema deployed on all service pages

### 90-Day Target (End of Q1 2026)
- ✅ Top 5 rankings for target keywords
- ✅ 300-400% organic traffic increase (300-400 clicks/month vs current 50)
- ✅ Performance Score 75+
- ✅ $15-20K MRR potential from organic leads

---

## BUDGET & TIMELINE SUMMARY

| Phase | Duration | Effort | Cost* | Team |
|-------|----------|--------|-------|------|
| Critical Week 1 | 1 week | 6-7 hrs | Internal | Dev + Content |
| Week 2 High Priority | 1 week | 4.5 hrs | Internal | Server + Dev |
| Content Expansion | 3 weeks | 15-18 hrs | Internal | Copywriter |
| Schema Implementation | 3 weeks | 2.5 hrs | Internal | Developer |
| Monitoring & Iteration | Ongoing | 5-10 hrs/mo | Internal | SEO Lead |
| **TOTAL (Q1)** | **8 weeks** | **25-30 hrs** | **Internal** | **3 people** |

*Assumes in-house team; would cost $3,000-5,000 if outsourced to agencies.

---

## SIGN-OFF & ACCOUNTABILITY

**Prepared by:** SEO Specialists (SKILL.md Audit)  
**Date:** March 7, 2026  
**Review Schedule:** Weekly checkins Mondays 10am  
**Success Owner:** [Your marketing lead]  
**Developer Lead:** [Your developer]  

---

**Next Step:** Schedule kickoff meeting to assign tasks and confirm timeline.

