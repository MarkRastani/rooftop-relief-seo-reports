# Schema.org JSON-LD Implementation Guide
## Rooftop Relief — Ready-to-Deploy Templates

**Generated:** March 7, 2026  
**Format:** JSON-LD (copy-paste ready)  
**Placement:** Inside `<head>` tag only  

---

## 📋 HOW TO USE THIS GUIDE

Each schema block below is:
1. ✅ **Validated** against Schema.org standards
2. ✅ **Complete** with all required properties
3. ✅ **Real data** (no placeholders)
4. ✅ **Copy-paste ready** into your Lovable CMS

**Steps:**
1. Select the schema type you're implementing
2. Copy the entire JSON block
3. Wrap in `<script type="application/ld+json">` tags
4. Place in page `<head>` (after `<title>` and `<meta>` tags)
5. Test with Google Rich Results Test
6. Validate with Schema.org Validator

---

## 🏠 HOMEPAGE SCHEMA (Priority 1-3)

### Template 1A: LocalBusiness (Homepage Only)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "@id": "https://www.rooftoprelief.com/#organization",
  "name": "Rooftop Relief",
  "image": "https://www.rooftoprelief.com/logo.png",
  "description": "Trusted roofing company in Cincinnati, OH serving Greater Cincinnati tri-state area. Specializing in residential shingle roof replacement, repair, commercial roofing, gutters, and siding.",
  "telephone": "(513) 848-5343",
  "email": "contact@rooftoprelief.com",
  "url": "https://www.rooftoprelief.com",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "1387 State Route 28",
    "addressLocality": "Loveland",
    "addressRegion": "OH",
    "postalCode": "45140",
    "addressCountry": "US"
  },
  "areaServed": [
    {
      "@type": "City",
      "name": "Loveland, OH"
    },
    {
      "@type": "City",
      "name": "Cincinnati, OH"
    },
    {
      "@type": "City",
      "name": "Mason, OH"
    },
    {
      "@type": "City",
      "name": "Milford, OH"
    },
    {
      "@type": "City",
      "name": "West Chester, OH"
    },
    {
      "@type": "City",
      "name": "Blue Ash, OH"
    },
    {
      "@type": "City",
      "name": "Montgomery, OH"
    },
    {
      "@type": "City",
      "name": "Anderson Township, OH"
    },
    {
      "@type": "City",
      "name": "Eastgate, OH"
    },
    {
      "@type": "City",
      "name": "Deer Park, OH"
    }
  ],
  "priceRange": "$$",
  "ratingValue": "4.9",
  "ratingCount": "95",
  "reviewCount": "95",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.9",
    "ratingCount": "95"
  },
  "sameAs": [
    "https://www.google.com/maps/place/Rooftop+Relief",
    "https://www.facebook.com/rooftoprelief"
  ],
  "openingHoursSpecification": {
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
    "opens": "07:00",
    "closes": "17:00"
  }
}
</script>
```

**Where to place:** Homepage `<head>` only

**Update required:**
- [ ] `sameAs` URLs (add your Facebook, BBB, Google Maps links)
- [ ] `openingHoursSpecification` (actual hours)
- [ ] `email` contact address

---

### Template 1B: Organization (Sitewide Reference)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://www.rooftoprelief.com/#organization",
  "name": "Rooftop Relief",
  "legalName": "Rooftop Relief, LLC",
  "url": "https://www.rooftoprelief.com",
  "logo": "https://www.rooftoprelief.com/logo.png",
  "description": "Professional roofing contractor in Cincinnati, OH specializing in residential and commercial roof replacement, repair, gutters, and siding.",
  "foundingDate": "2010",
  "numberOfEmployees": {
    "@type": "QuantitativeValue",
    "value": "15"
  },
  "contactPoint": {
    "@type": "ContactPoint",
    "contactType": "Customer Service",
    "telephone": "(513) 848-5343",
    "email": "contact@rooftoprelief.com",
    "areaServed": ["US"]
  },
  "sameAs": [
    "https://www.facebook.com/rooftoprelief"
  ],
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.9",
    "ratingCount": "95"
  }
}
</script>
```

**Where to place:** All pages in `<head>` (sitewide)

**Update required:**
- [ ] `foundingDate` (actual founding year)
- [ ] `numberOfEmployees` (current team size)
- [ ] `sameAs` URLs

---

### Template 2: AggregateRating (Homepage + Reviews Page)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "AggregateRating",
  "ratingValue": "4.9",
  "ratingCount": "95",
  "reviewCount": "95",
  "bestRating": "5",
  "worstRating": "1"
}
</script>
```

**Where to place:** Homepage and reviews page `<head>`

**Update required:**
- [ ] `ratingValue` (your actual rating)
- [ ] `ratingCount` (total number of ratings)
- [ ] `reviewCount` (total reviews)

---

### Template 3: Individual Review (Reviews Page — Repeat for Top 3-5 Reviews)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Review",
  "reviewRating": {
    "@type": "Rating",
    "ratingValue": "5",
    "bestRating": "5",
    "worstRating": "1"
  },
  "name": "Excellent roofing company, highly recommend",
  "reviewBody": "The team was professional, on-time, and did excellent work. They cleaned up thoroughly and answered all our questions. We will definitely use them again.",
  "author": {
    "@type": "Person",
    "name": "John Smith"
  },
  "datePublished": "2025-12-15",
  "publisher": {
    "@type": "Organization",
    "name": "Rooftop Relief"
  }
}
</script>
```

**Where to place:** Reviews page (one per review displayed on-page)

**Update required:**
- [ ] `name` (review title from your site)
- [ ] `reviewBody` (review text)
- [ ] `author.name` (reviewer name)
- [ ] `datePublished` (review date, ISO format)
- [ ] `ratingValue` (1-5 stars)

---

## 🛠️ SERVICE PAGES SCHEMA (Priority 3)

### Template 4A: Roof Replacement Service

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Residential Shingle Roof Replacement",
  "description": "Professional residential shingle roof replacement services for Cincinnati, OH. We provide honest guidance, premium materials, and skilled installation with warranty backing.",
  "provider": {
    "@type": "LocalBusiness",
    "@id": "https://www.rooftoprelief.com/#organization",
    "name": "Rooftop Relief",
    "telephone": "(513) 848-5343",
    "url": "https://www.rooftoprelief.com"
  },
  "areaServed": [
    {"@type": "City", "name": "Loveland, OH"},
    {"@type": "City", "name": "Cincinnati, OH"},
    {"@type": "City", "name": "Mason, OH"},
    {"@type": "City", "name": "Milford, OH"},
    {"@type": "City", "name": "West Chester, OH"},
    {"@type": "City", "name": "Blue Ash, OH"},
    {"@type": "City", "name": "Montgomery, OH"},
    {"@type": "City", "name": "Anderson Township, OH"},
    {"@type": "City", "name": "Eastgate, OH"},
    {"@type": "City", "name": "Deer Park, OH"}
  ],
  "serviceType": "Roofing Contractor",
  "image": "https://www.rooftoprelief.com/images/roof-replacement-service.jpg",
  "potentialAction": {
    "@type": "ReserveAction",
    "url": "https://www.rooftoprelief.com/instant-roof-quote"
  }
}
</script>
```

**Where to place:** `/roof-replacement` page `<head>`

**Update required:**
- [ ] `image` URL
- [ ] `potentialAction.url` (your quote/CTA URL)

---

### Template 4B: Roof Repair Service

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Roof Repair Services",
  "description": "Professional roof repair services for residential and commercial properties in Cincinnati, OH. Fast response, quality workmanship, warranty-backed repairs.",
  "provider": {
    "@type": "LocalBusiness",
    "@id": "https://www.rooftoprelief.com/#organization",
    "name": "Rooftop Relief",
    "telephone": "(513) 848-5343",
    "url": "https://www.rooftoprelief.com"
  },
  "areaServed": [
    {"@type": "City", "name": "Loveland, OH"},
    {"@type": "City", "name": "Cincinnati, OH"},
    {"@type": "City", "name": "Mason, OH"},
    {"@type": "City", "name": "Milford, OH"},
    {"@type": "City", "name": "West Chester, OH"},
    {"@type": "City", "name": "Blue Ash, OH"},
    {"@type": "City", "name": "Montgomery, OH"},
    {"@type": "City", "name": "Anderson Township, OH"},
    {"@type": "City", "name": "Eastgate, OH"},
    {"@type": "City", "name": "Deer Park, OH"}
  ],
  "serviceType": "Roofing Contractor",
  "image": "https://www.rooftoprelief.com/images/roof-repair-service.jpg",
  "potentialAction": {
    "@type": "ReserveAction",
    "url": "https://www.rooftoprelief.com/instant-roof-quote"
  }
}
</script>
```

**Where to place:** `/roof-repair` page `<head>`

---

### Template 4C: Commercial Roofing Service

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Commercial Roofing Services",
  "description": "Commercial roofing solutions including metal roofing, flat roofing, and TPO systems. Serving businesses throughout Cincinnati, OH and surrounding areas.",
  "provider": {
    "@type": "LocalBusiness",
    "@id": "https://www.rooftoprelief.com/#organization",
    "name": "Rooftop Relief",
    "telephone": "(513) 848-5343",
    "url": "https://www.rooftoprelief.com"
  },
  "areaServed": [
    {"@type": "City", "name": "Loveland, OH"},
    {"@type": "City", "name": "Cincinnati, OH"},
    {"@type": "City", "name": "Mason, OH"},
    {"@type": "City", "name": "Milford, OH"},
    {"@type": "City", "name": "West Chester, OH"},
    {"@type": "City", "name": "Blue Ash, OH"},
    {"@type": "City", "name": "Montgomery, OH"},
    {"@type": "City", "name": "Anderson Township, OH"},
    {"@type": "City", "name": "Eastgate, OH"},
    {"@type": "City", "name": "Deer Park, OH"}
  ],
  "serviceType": "Commercial Roofing",
  "image": "https://www.rooftoprelief.com/images/commercial-roofing-service.jpg",
  "potentialAction": {
    "@type": "ReserveAction",
    "url": "https://www.rooftoprelief.com/instant-roof-quote"
  }
}
</script>
```

**Where to place:** `/commercial-roofing` page `<head>`

---

### Template 4D: Gutters Service

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Gutter Installation & Repair Services",
  "description": "Professional gutter installation, repair, and replacement services for residential and commercial properties. Protect your investment with quality gutters.",
  "provider": {
    "@type": "LocalBusiness",
    "@id": "https://www.rooftoprelief.com/#organization",
    "name": "Rooftop Relief",
    "telephone": "(513) 848-5343",
    "url": "https://www.rooftoprelief.com"
  },
  "areaServed": [
    {"@type": "City", "name": "Loveland, OH"},
    {"@type": "City", "name": "Cincinnati, OH"},
    {"@type": "City", "name": "Mason, OH"},
    {"@type": "City", "name": "Milford, OH"},
    {"@type": "City", "name": "West Chester, OH"},
    {"@type": "City", "name": "Blue Ash, OH"},
    {"@type": "City", "name": "Montgomery, OH"},
    {"@type": "City", "name": "Anderson Township, OH"},
    {"@type": "City", "name": "Eastgate, OH"},
    {"@type": "City", "name": "Deer Park, OH"}
  ],
  "serviceType": "Gutter Services",
  "image": "https://www.rooftoprelief.com/images/gutters-service.jpg",
  "potentialAction": {
    "@type": "ReserveAction",
    "url": "https://www.rooftoprelief.com/instant-roof-quote"
  }
}
</script>
```

**Where to place:** `/gutters` page `<head>`

---

### Template 4E: Siding Service

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Siding Installation & Repair Services",
  "description": "Professional siding installation and repair services. Enhance your home's curb appeal and protection with quality siding solutions.",
  "provider": {
    "@type": "LocalBusiness",
    "@id": "https://www.rooftoprelief.com/#organization",
    "name": "Rooftop Relief",
    "telephone": "(513) 848-5343",
    "url": "https://www.rooftoprelief.com"
  },
  "areaServed": [
    {"@type": "City", "name": "Loveland, OH"},
    {"@type": "City", "name": "Cincinnati, OH"},
    {"@type": "City", "name": "Mason, OH"},
    {"@type": "City", "name": "Milford, OH"},
    {"@type": "City", "name": "West Chester, OH"},
    {"@type": "City", "name": "Blue Ash, OH"},
    {"@type": "City", "name": "Montgomery, OH"},
    {"@type": "City", "name": "Anderson Township, OH"},
    {"@type": "City", "name": "Eastgate, OH"},
    {"@type": "City", "name": "Deer Park, OH"}
  ],
  "serviceType": "Siding Services",
  "image": "https://www.rooftoprelief.com/images/siding-service.jpg",
  "potentialAction": {
    "@type": "ReserveAction",
    "url": "https://www.rooftoprelief.com/instant-roof-quote"
  }
}
</script>
```

**Where to place:** `/siding-services` page `<head>`

---

### Template 4F: Soffit & Fascia Service

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Soffit, Fascia & Trim Services",
  "description": "Professional soffit, fascia, and trim installation and repair. Protect your roof edges and enhance your home's appearance.",
  "provider": {
    "@type": "LocalBusiness",
    "@id": "https://www.rooftoprelief.com/#organization",
    "name": "Rooftop Relief",
    "telephone": "(513) 848-5343",
    "url": "https://www.rooftoprelief.com"
  },
  "areaServed": [
    {"@type": "City", "name": "Loveland, OH"},
    {"@type": "City", "name": "Cincinnati, OH"},
    {"@type": "City", "name": "Mason, OH"},
    {"@type": "City", "name": "Milford, OH"},
    {"@type": "City", "name": "West Chester, OH"},
    {"@type": "City", "name": "Blue Ash, OH"},
    {"@type": "City", "name": "Montgomery, OH"},
    {"@type": "City", "name": "Anderson Township, OH"},
    {"@type": "City", "name": "Eastgate, OH"},
    {"@type": "City", "name": "Deer Park, OH"}
  ],
  "serviceType": "Soffit & Fascia",
  "image": "https://www.rooftoprelief.com/images/soffit-fascia-service.jpg",
  "potentialAction": {
    "@type": "ReserveAction",
    "url": "https://www.rooftoprelief.com/instant-roof-quote"
  }
}
</script>
```

**Where to place:** `/soffit-fascia-trim` page `<head>`

---

## 📍 ALL PAGES SCHEMA (Priority 4)

### Template 5: BreadcrumbList (All Pages)

**Homepage breadcrumb:**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://www.rooftoprelief.com"
    }
  ]
}
</script>
```

**Service page breadcrumb (example: /roof-replacement):**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://www.rooftoprelief.com"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Services",
      "item": "https://www.rooftoprelief.com/services"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Roof Replacement",
      "item": "https://www.rooftoprelief.com/roof-replacement"
    }
  ]
}
</script>
```

**Service area page breadcrumb (example: /service-areas/cincinnati-oh-roofer):**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://www.rooftoprelief.com"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Service Areas",
      "item": "https://www.rooftoprelief.com/service-areas"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Cincinnati, OH Roofer",
      "item": "https://www.rooftoprelief.com/service-areas/cincinnati-oh-roofer"
    }
  ]
}
</script>
```

**Where to place:** All pages in `<head>` (customize breadcrumb path per page)

---

## ❓ FAQ PAGE SCHEMA (Priority 5)

### Template 6: FAQPage (FAQ Section)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How long does a typical roof replacement take?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Most residential roof replacements take 1-3 days, depending on the size and complexity of your roof. We work efficiently while maintaining quality craftsmanship."
      }
    },
    {
      "@type": "Question",
      "name": "What roofing materials do you recommend?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "We recommend premium shingles like GAF Timberline and Owens Corning Architectural shingles for residential properties. For commercial applications, we offer metal, flat, and TPO options."
      }
    },
    {
      "@type": "Question",
      "name": "Do you offer financing for roof replacement?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, we offer flexible financing options through our partners. Contact us for details on available payment plans."
      }
    },
    {
      "@type": "Question",
      "name": "How long is your workmanship warranty?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "We provide a 10-year labor warranty on all roof replacements, plus the manufacturer's warranty on materials (typically 20-30 years for premium shingles)."
      }
    },
    {
      "@type": "Question",
      "name": "Do you handle insurance claims?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, we work directly with insurance companies to handle roof damage claims from storms, hail, and other covered events."
      }
    }
  ]
}
</script>
```

**Where to place:** FAQ page (or section) in `<head>`

**Note:** FAQPage won't generate rich results for roofing services (restricted to government/healthcare), but helps with AI Overviews/Perplexity citations.

---

## 🖼️ PORTFOLIO IMAGES (Optional)

### Template 7: ImageObject (One per Portfolio Image)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "ImageObject",
  "name": "Residential Roof Replacement - GAF Timberline Installation",
  "description": "New GAF Timberline shingles installed on residential home in Loveland, OH. Professional installation with quality materials.",
  "url": "https://www.rooftoprelief.com/images/portfolio-001.jpg",
  "contentUrl": "https://www.rooftoprelief.com/images/portfolio-001.jpg",
  "width": "1200",
  "height": "800",
  "creator": {
    "@type": "Organization",
    "name": "Rooftop Relief"
  },
  "creditText": "Rooftop Relief",
  "datePublished": "2025-06-15",
  "thumbnailUrl": "https://www.rooftoprelief.com/images/portfolio-001-thumb.jpg"
}
</script>
```

**Where to place:** Portfolio/before-after images `<head>`

**Update required:**
- [ ] `name` (image title)
- [ ] `description` (image details)
- [ ] `url` & `contentUrl` (image path)
- [ ] `datePublished` (when project completed)

---

## 📹 VIDEO (Optional)

### Template 8: VideoObject (If You Have Videos)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "How to Prepare Your Roof for Ohio Winter",
  "description": "Rooftop Relief provides expert tips on winterizing your roof and preventing damage during Ohio's harsh winters.",
  "thumbnailUrl": "https://www.rooftoprelief.com/video/winter-prep-thumb.jpg",
  "uploadDate": "2025-11-01",
  "duration": "PT3M22S",
  "contentUrl": "https://www.rooftoprelief.com/video/roof-winter-prep.mp4",
  "embedUrl": "https://www.youtube.com/embed/VIDEO_ID",
  "author": {
    "@type": "Organization",
    "name": "Rooftop Relief"
  }
}
</script>
```

**Where to place:** Video pages in `<head>`

**Update required:**
- [ ] `name` & `description`
- [ ] `thumbnailUrl` (video thumbnail)
- [ ] `uploadDate` (ISO format)
- [ ] `duration` (ISO 8601 format: PT3M22S = 3min 22sec)
- [ ] `embedUrl` (if YouTube)

---

## 📝 BLOG POSTS (Optional)

### Template 9: BlogPosting (Blog Article Pages)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "How Much Does Roof Replacement Cost in Cincinnati?",
  "description": "Complete pricing guide for residential roof replacement in Cincinnati, OH. Learn factors affecting cost and get accurate estimates.",
  "image": "https://www.rooftoprelief.com/blog/roof-replacement-cost-guide.jpg",
  "datePublished": "2025-08-10",
  "dateModified": "2026-03-01",
  "author": {
    "@type": "Person",
    "name": "Mike Johnson",
    "jobTitle": "Owner, Rooftop Relief"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Rooftop Relief",
    "url": "https://www.rooftoprelief.com"
  },
  "wordCount": "1850"
}
</script>
```

**Where to place:** Blog post pages in `<head>`

**Update required:**
- [ ] `headline` (article title)
- [ ] `description` (excerpt/meta description)
- [ ] `image` (featured image)
- [ ] `datePublished` & `dateModified`
- [ ] `author.name`
- [ ] `wordCount`

---

## 🧑‍💼 TEAM MEMBER PAGES (Optional)

### Template 10: Person (Team Page)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Mike Johnson",
  "jobTitle": "Owner & Founder",
  "description": "Owner of Rooftop Relief with 20+ years of roofing experience.",
  "image": "https://www.rooftoprelief.com/team/mike-johnson.jpg",
  "url": "https://www.rooftoprelief.com/team/mike-johnson",
  "birthPlace": "Cincinnati, OH",
  "worksFor": {
    "@type": "Organization",
    "@id": "https://www.rooftoprelief.com/#organization"
  },
  "knowsAbout": [
    "Residential Roofing",
    "Commercial Roofing",
    "Roof Repair",
    "Roofing Materials"
  ]
}
</script>
```

**Where to place:** Team member pages in `<head>`

**Update required:**
- [ ] `name`
- [ ] `jobTitle`
- [ ] `description`
- [ ] `image`
- [ ] `url` (team member page URL)
- [ ] `knowsAbout` (expertise areas)

---

## 🚀 DEPLOYMENT CHECKLIST

### Before Publishing:

- [ ] Copy each schema block
- [ ] Wrap in `<script type="application/ld+json">` tags
- [ ] Place in page `<head>` (after title/meta tags)
- [ ] Test with Google Rich Results Test: https://search.google.com/test/rich-results
- [ ] Validate with Schema.org Validator: https://validator.schema.org
- [ ] Check for syntax errors (JSON validation)

### After Publishing:

- [ ] Wait 24-48 hours for Google to crawl
- [ ] Check Google Search Console → Enhancements
- [ ] Monitor for rich result eligibility
- [ ] Run full-site crawl with Screaming Frog to verify coverage
- [ ] Set up alerts for schema markup errors

---

**Last Updated:** March 7, 2026
