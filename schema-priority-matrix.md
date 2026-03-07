# Schema.org Implementation Priority Matrix
## Rooftop Relief — Quick Action Guide

**Generated:** March 7, 2026

---

## 🎯 PRIORITY MATRIX

### 🔴 PHASE 1: CRITICAL (Week 1-2)
**Expected Impact:** Local pack visibility + star ratings in search results

| Rank | Schema Type | Where | Impact | Status |
|------|---|---|---|---|
| **1** | **LocalBusiness** | Homepage `<head>` | Local pack, GBP enhanced display | ⏳ TODO |
| **2** | **AggregateRating** | Homepage + reviews page | ⭐ Star ratings in SERPs | ⏳ TODO |
| **3** | **Service** (8 variants) | Each service page | Service snippets + local pack | ⏳ TODO |
| **4** | **BreadcrumbList** | All pages | Breadcrumb display | ⏳ TODO |

**Templates:** See `schema-implementation-templates.md` (Templates 1A, 2, 3, 4A-4F, 5)

---

### 🟡 PHASE 2: HIGH (Week 3-4)
**Expected Impact:** Enhanced local signals + AI citation readiness

| Rank | Schema Type | Where | Impact | Status |
|------|---|---|---|---|
| **5** | **Organization** | Sitewide (all pages) | Knowledge Graph signals | ⏳ TODO |
| **6** | **FAQPage** | FAQ section | GEO optimization (AI Overviews) | ⏳ TODO |
| **7** | **Review** (Multiple) | Reviews page | Review snippets | ⏳ TODO |

**Templates:** See `schema-implementation-templates.md` (Templates 1B, 6, 3)

---

### 🟢 PHASE 3: MEDIUM (Week 5-6)
**Expected Impact:** Image/video search visibility

| Rank | Schema Type | Where | Impact | Status |
|------|---|---|---|---|
| **8** | **ImageObject** | Portfolio images | Image search visibility | ⏳ TODO |
| **9** | **VideoObject** | (If applicable) | Video search visibility | ⏳ TODO |

**Templates:** See `schema-implementation-templates.md` (Templates 7, 8)

---

### 🔵 PHASE 4: LOW (Week 7+)
**Expected Impact:** Long-tail visibility

| Rank | Schema Type | Where | Impact | Status |
|------|---|---|---|---|
| **10** | **BlogPosting** | Blog articles | Article snippets | ⏳ TODO |
| **11** | **Person** | Team pages | Staff credibility signals | ⏳ TODO |

**Templates:** See `schema-implementation-templates.md` (Templates 9, 10)

---

## 📋 IMPLEMENTATION STEPS

### For Phase 1 (Week 1-2) — HIGH IMPACT

#### Step 1: LocalBusiness (Homepage)
```
1. Go to: https://www.rooftoprelief.com
2. Open developer console (right-click → Inspect)
3. Find </head> tag
4. Add LocalBusiness JSON-LD block (Template 1A)
5. Update: sameAs URLs, openingHoursSpecification
6. Test with: https://search.google.com/test/rich-results
7. Validate with: https://validator.schema.org
```

**Time estimate:** 15 minutes  
**Copy-paste template:** `schema-implementation-templates.md` → Template 1A

---

#### Step 2: Organization (Sitewide)
```
1. Add to ALL pages in <head> (Template 1B)
2. This is sitewide — appears on every page template
3. Update foundingDate, numberOfEmployees, sameAs
4. Test with Google Rich Results Test
```

**Time estimate:** 5 minutes  
**Copy-paste template:** `schema-implementation-templates.md` → Template 1B

---

#### Step 3: AggregateRating (Homepage + Reviews Page)
```
1. Homepage <head> → Add Template 2
2. Reviews page <head> → Add Template 2 (same)
3. Update: ratingValue, ratingCount, reviewCount
4. Must match your actual Google ratings
5. Test both pages with Rich Results Test
```

**Time estimate:** 10 minutes  
**Copy-paste template:** `schema-implementation-templates.md` → Template 2

---

#### Step 4: Service Schema (All Service Pages)
```
1. /roof-replacement → Template 4A
2. /roof-repair → Template 4B
3. /commercial-roofing → Template 4C
4. /gutters → Template 4D
5. /siding-services → Template 4E
6. /soffit-fascia-trim → Template 4F
7. Other service pages → Customize Template 4 variant

For each:
- Update: name, description, image, potentialAction.url
- Keep: areaServed cities (same for all)
- Test each page individually
```

**Time estimate:** 30 minutes (6 pages × 5 min)  
**Copy-paste templates:** `schema-implementation-templates.md` → Templates 4A-4F

---

#### Step 5: BreadcrumbList (All Pages)
```
1. Create a BreadcrumbList component (Template 5)
2. Customize breadcrumb structure per page:
   - Homepage: Home only
   - Service pages: Home > Services > Service Name
   - Service area pages: Home > Service Areas > City Name
   - Blog posts: Home > Blog > Post Title
3. Test 2-3 representative pages

This is CRITICAL if you want breadcrumbs in search results
```

**Time estimate:** 30 minutes  
**Copy-paste template:** `schema-implementation-templates.md` → Template 5

---

## ✅ VALIDATION SEQUENCE

After implementing Phase 1, validate in this order:

### Daily (After each implementation)
```
1. Run Google Rich Results Test: https://search.google.com/test/rich-results
   - Paste homepage URL
   - Check for red/yellow warnings
   - Fix any errors before moving to next schema

2. Schema.org Validator: https://validator.schema.org
   - Paste page URL
   - Check for @context, @type, required properties
```

### Weekly (After all Phase 1 complete)
```
1. Screaming Frog SEO Spider
   - Run full crawl of rooftoprelief.com
   - Filter for JSON-LD detection
   - Verify all pages have schema markup
   - Export report

2. Google Search Console
   - Check "Enhancements" tab
   - Look for "Rich Results" eligibility
   - Check for any manual actions
```

---

## 🔍 TESTING TOOLS

### Must-Use Tools:

1. **Google Rich Results Test**
   - URL: https://search.google.com/test/rich-results
   - Run: After each schema implementation
   - Check: Error/warning messages
   - Fix: Any red flags before publishing

2. **Schema.org Validator**
   - URL: https://validator.schema.org
   - Run: Weekly full-site validation
   - Check: @context, @type, required/recommended properties
   - Output: JSON-LD structure validation

3. **Google Search Console**
   - Go to: Search Console → Enhancements
   - Check: Rich results eligibility
   - Monitor: Schema markup errors
   - Alert: Manual actions or issues

4. **Screaming Frog (SEO Spider)**
   - Download: https://www.screamingfrog.co.uk/seo-spider/
   - Feature: JSON-LD detection module
   - Run: Full site crawl
   - Report: Schema coverage by page type

---

## 📊 SUCCESS METRICS

### Track These KPIs:

**Week 1-2 (After Phase 1):**
- [ ] LocalBusiness rich results show in search
- [ ] Star ratings (4.9★) appear in SERPs
- [ ] Service schema validated on 8 service pages
- [ ] BreadcrumbList working on article pages

**Month 1 (After Phase 2):**
- [ ] Search Console shows rich result eligibility
- [ ] No schema markup errors in console
- [ ] Increase in CTR from featured snippets
- [ ] Organization schema in Knowledge Graph signals

**Month 2-3 (Ongoing):**
- [ ] Organic traffic increase from local keywords
- [ ] Lower CPC in paid search (if testing)
- [ ] Improved local pack rankings
- [ ] More inquiries from organic search

---

## 🏗️ TECHNICAL SETUP

### For Lovable CMS:

**Recommended approach:**
1. Create a `<SchemaMarkup>` component
2. Make it templatable for different page types
3. Pass in data as props (name, phone, service type, etc.)
4. Render as JSON-LD in `<head>` using `next/head` or equivalent

**Example structure:**
```
/components
  ├── SchemaLocalBusiness.tsx
  ├── SchemaService.tsx
  ├── SchemaBreadcrumb.tsx
  ├── SchemaAggregateRating.tsx
  ├── SchemaOrganization.tsx
  └── index.ts (export all)
```

Each component generates JSON-LD and is placed in page `<head>`.

---

## 🚨 COMMON MISTAKES TO AVOID

❌ **DON'T:**
- Use relative URLs (e.g., `/roof-replacement` instead of full URL)
- Include placeholder text (e.g., "[Business Name]")
- Use `http://` instead of `https://` for @context
- Place schema in `<body>` instead of `<head>`
- Mix multiple @type values (invalid JSON)
- Forget to update dates to ISO 8601 format

✅ **DO:**
- Double-check all URLs are absolute
- Test with Rich Results Test first
- Place all schema in `<head>`
- Use `https://schema.org` for @context
- Keep @type singular and valid
- Use ISO 8601 dates: YYYY-MM-DD or YYYY-MM-DDTHH:MM:SSZ

---

## 📞 QUICK REFERENCE

| File | Purpose | Priority |
|------|---------|----------|
| `schema-analysis-recommendations.md` | Full analysis with rationale | Reference |
| `schema-implementation-templates.md` | Copy-paste ready JSON-LD blocks | **MAIN** |
| `schema-priority-matrix.md` | This file — quick action guide | **START HERE** |

---

## 🚀 GET STARTED NOW

### Start with Phase 1 (Week 1-2):

1. **Open:** `schema-implementation-templates.md`
2. **Copy:** Template 1A (LocalBusiness)
3. **Paste:** Into homepage `<head>`
4. **Update:** Business data (phone, hours, social URLs)
5. **Test:** https://search.google.com/test/rich-results
6. **Validate:** https://validator.schema.org
7. **Repeat:** For Templates 2, 3, 4A-4F, 5

**Estimated time:** 2-3 hours for all Phase 1 schemas

---

**Last Updated:** March 7, 2026  
**Status:** Ready for implementation
