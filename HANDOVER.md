# KVS Cooper Vains Integrated Solutions — Website Handover & Architectural Documentation

**Document Version:** 1.0.0  
**Handover Date:** 11 November 2026  
**Service Provider (Issued By):** Prajana Business Solution  
**Client (Issued To):** KVS Cooper Vains Integrated Solutions (Attn: Krishna Chaudhary)  
**Project:** Production HVAC Web Platform & Lead Generation Engine  
**Deployment Platform:** Netlify  
**Target Custom Domain:** Main custom domain will be connected (in 1–2 days)

---

## 1. Executive Summary & Handover Scope

Prajana Business Solution has designed, engineered, tested, and handed over the full-scale production web application for **KVS Cooper Vains Integrated Solutions**. The solution is engineered specifically for the HVAC, commercial refrigeration, and residential air-conditioning market across Gurugram, Delhi, and the wider Delhi NCR area.

### Key Deliverables Completed
1. **Modern Responsive Web Application:** Built with React 19, TypeScript, Vite, and Tailwind CSS.
2. **Precision Motion UI:** Subtle cooling/airflow-inspired micro-interactions and scroll-reveals built on Framer Motion.
3. **Bilingual Localization System:** Full English and Hindi real-time language switcher (`LanguageContext`).
4. **Interactive Diagnostic Symptom Checker:** Vector-based triage tool allowing customers to troubleshoot cooling issues.
5. **Locality Service Coverage Hub:** Gurugram and Delhi NCR service directory covering 9 strategic zones.
6. **Zero-Cost Lead Automation:** Headless submission direct to Google Forms response endpoints + instant 1-tap WhatsApp dispatch.
7. **Local SEO & Schema.org Markup:** Local business JSON-LD schemas (`HVACBusiness`, `HowTo`, `BreadcrumbList`), sitemap.xml, robots.txt, and canonical hreflang tags.
8. **Brand & Identity Consistency:** Strict compliance with KVS Cooper Vains naming, color tokens (`navy`, `copper`, `ice`), and zero emojis (100% crisp Lucide SVG vector iconography).

---

## 2. Core Repository & Access Details

| Resource | Detail / URL |
| :--- | :--- |
| **GitHub Repository** | [https://github.com/kvscoppervains-cmyk/website-kvs.git](https://github.com/kvscoppervains-cmyk/website-kvs.git) |
| **Active Production Branch** | `main` |
| **Local Working Directory** | `d:\program\KVS AC` |
| **Live Hosting Platform** | Netlify |
| **Digital Invoice** | `/invoice.html` (`http://localhost:5173/invoice.html`) |

---

## 3. Communication & Business Identifiers Used in Code

All communication channels, links, and contact elements across the application reference the centralized configuration file: [`src/data/config.ts`](file:///d:/program/KVS%20AC/src/data/config.ts).

* **Official Company Name:** KVS Cooper Vains Integrated Solutions
* **Short Brand Name:** KVS Cooper Vains
* **Managing Director / Founder:** Krishna Chaudhary
* **Official Contact Number:** `+91 79828 90653`
* **Official Email Address:** `kvscoppervains@gmail.com`
* **Raw Dial Link (`tel:`):** `+917982890653`
* **WhatsApp Business Integration:** `+91 79828 90653` (Formatted: `917982890653`)
  * **WhatsApp API Link:** `https://wa.me/917982890653?text=...`
* **Registered Address:** 235/18, Khandsa Marg, Laxmi Garden, Gurugram, Haryana – 122001, India
* **Google Maps Coordinates:** `28.4518433, 77.0156097` ([View Map Link](https://maps.app.goo.gl/VmTAscoi7AKshPrW9))
* **Google Forms Action Endpoint:**  
  `https://docs.google.com/forms/d/e/1FAIpQLSeujZa58yQUqMSsEh13VfQgzds79i0_8Z6ie8OJyiSUsAGvyg/formResponse`

---

## 4. Architectural Overview & Technical Stack

```
                     ┌──────────────────────────────────────────────┐
                     │          Vite + React 19 Application         │
                     │          (TypeScript + Tailwind CSS)         │
                     └──────────────────────┬───────────────────────┘
                                            │
               ┌────────────────────────────┼────────────────────────────┐
               ▼                            ▼                            ▼
  ┌─────────────────────────┐  ┌─────────────────────────┐  ┌─────────────────────────┐
  │     LanguageContext     │  │      Framer Motion      │  │     React Router v7     │
  │  (EN / HI Localization) │  │  (Choreographed Reveals)│  │    (Multi-page views)   │
  └─────────────────────────┘  └─────────────────────────┘  └─────────────────────────┘
               │                            │                            │
               └────────────────────────────┼────────────────────────────┘
                                            │
                                            ▼
                     ┌──────────────────────────────────────────────┐
                     │            Lead Dispatch Channels            │
                     │  1. Google Forms (Headless CORS Submission)  │
                     │  2. WhatsApp Instant Deep-links              │
                     │  3. Direct Telephone Hotline Click-to-Call   │
                     └──────────────────────────────────────────────┘
```

### 1. Build Pipeline & Modern Stack
* **React 19 & TypeScript:** Provides type safety and fast reconciliation without runtime memory overhead.
* **Vite 6:** Ultra-fast bundling, HMR, and production roll-up with chunk splitting (`vendor`, `motion`, `icons`).
* **Tailwind CSS 3.4:** Atomic CSS with custom brand extension:
  * Brand tokens: `navy-950` (`#0B1322`), `navy-900` (`#101D32`), `copper` (`#B87548`), `ice` (`#0077C8`).
  * Layout bounds: Normalized container max-width (`1180px`) with responsive desktop gutters (`px-4 sm:px-8 lg:px-14 xl:px-16`) to eliminate stretched layouts on ultrawide monitors.

### 2. Localization Architecture (`LanguageContext`)
* Located at [`src/context/LanguageContext.tsx`](file:///d:/program/KVS%20AC/src/context/LanguageContext.tsx).
* Synchronizes language state (`en` or `hi`) throughout all child components without causing layout shifts or page reloads.
* Persists choice in browser `localStorage` and dynamically updates document `lang` attributes.

### 3. Motion & Animation System ("Precision in Motion")
* Located at [`src/utils/motion.ts`](file:///d:/program/KVS%20AC/src/utils/motion.ts).
* Features staggered card entrances, cubic-bezier ease transitions, floating badges, and top-reading scroll progress indicator in the Navbar.
* Fully respects user accessibility preferences through `useReducedMotion()`.

### 4. Headless Lead Generation (Google Forms)
* Located at [`src/components/EnquiryForm.tsx`](file:///d:/program/KVS%20AC/src/components/EnquiryForm.tsx).
* Sends submission directly to Google Forms via `mode: 'no-cors'` POST requests, eliminating the need for paid form backend services.
* Validates 10-digit Indian mobile numbers (`^[6-9]\d{9}$`) before dispatch.

### 5. Technical SEO & Schema.org Architecture
* Located at [`src/components/SEO.tsx`](file:///d:/program/KVS%20AC/src/components/SEO.tsx).
* Automatically injects `HVACBusiness`, `HowTo`, and `BreadcrumbList` JSON-LD schemas on runtime.
* Enforces canonical URLs and bilingual `hreflang` alternate links (`en-IN`, `hi-IN`, `x-default`).

---

## 5. File Structure Reference

```
d:\program\KVS AC\
├── index.html                   # HTML entry point, SEO meta, preconnects, favicon
├── package.json                 # Dependency definitions and build scripts
├── vite.config.ts               # Vite bundler config with chunking strategy
├── tailwind.config.js           # Tailwind theme tokens & 1180px container bounds
├── public/
│   ├── invoice.html             # Printable Tax Invoice for client handover
│   ├── logo.png                 # Official KVS Cooper Vains logo
│   ├── robots.txt               # Search bot crawling rules
│   ├── sitemap.xml              # XML Sitemap for search engines
│   └── images/                  # Compressed webp/jpg photography assets
└── src/
    ├── App.tsx                  # Root layout, navigation, modals & routes
    ├── main.tsx                 # React entry point
    ├── index.css                # Global styles, scrollbar, font imports
    ├── context/
    │   └── LanguageContext.tsx  # Bilingual state & translations provider
    ├── data/
    │   ├── config.ts            # Central company information & contact links
    │   └── servicesData.ts      # Structured service data, FAQs & reviews
    ├── components/
    │   ├── Navbar.tsx           # Sticky nav, reading bar, mobile drawer
    │   ├── Hero.tsx             # Precision dark-mode card hero section
    │   ├── RepairProblems.tsx   # 3-card problem overview & symptom triage
    │   ├── ServiceCategories.tsx# 4 core HVAC category cards
    │   ├── WhyChooseUs.tsx      # Feature stack + technician image
    │   ├── FounderSection.tsx   # Krishna Chaudhary leadership card
    │   ├── ServiceLocations.tsx # 9-zone Gurugram/NCR locality directory
    │   ├── CustomerReviews.tsx  # Horizontal review carousel
    │   ├── FaqAccordion.tsx     # Accordion FAQ component
    │   ├── EnquiryForm.tsx      # Google Forms lead capture form
    │   ├── Footer.tsx           # Watermark footer & legal links
    │   └── SEO.tsx              # Dynamic OpenGraph, Twitter & Schema tags
    └── pages/
        ├── HomePage.tsx         # Comprehensive homepage view
        ├── AboutPage.tsx        # Company background, vision & pillars
        ├── ContactPage.tsx      # Direct booking hotline & map
        └── ServiceDetailPage.tsx# Deep-dive service landing pages
```

---

## 6. Netlify Custom Domain Connection Guide (For Tomorrow / Day After)

The website is currently deployed and running live on **Netlify**. Follow these steps to map your main custom domain once DNS access is ready.

### Step 1: Add Custom Domain in Netlify
1. Log into your **Netlify Dashboard** ([app.netlify.com](https://app.netlify.com)).
2. Select the site: `KVS-AC` (or your Netlify project name).
3. Navigate to: **Site Configuration** > **Domain management**.
4. Click **Add a domain** (or **Add domain alias**).
5. Enter your main custom domain and click **Verify**, then click **Add domain**.

### Step 2: Configure DNS at Your Domain Registrar
Log into your domain registrar (GoDaddy, BigRock, Namecheap, Google Domains / Squarespace) and update the DNS records:

#### Option A: Recommended Netlify DNS Records
| Record Type | Host / Name | Target / Value | TTL |
| :--- | :--- | :--- | :--- |
| **A Record** | `@` (or blank) | `75.2.60.5` | 3600 (1 hour) |
| **CNAME** | `www` | `<your-site-name>.netlify.app` | 3600 (1 hour) |

#### Option B: Netlify Managed DNS (Alternative)
1. In Netlify, click **Set up Netlify DNS** for your main custom domain.
2. Netlify will provide 4 nameservers (e.g., `dns1.p01.nsone.net`, `dns2.p01.nsone.net`...).
3. Replace the registrar’s existing nameservers with Netlify's 4 nameservers.

### Step 3: SSL / HTTPS Provisioning
1. Once DNS records are saved, allow **1 to 24 hours** for global DNS propagation.
2. Under Netlify's **HTTPS** section, click **Verify DNS configuration**.
3. Netlify will automatically provision a free **Let's Encrypt SSL certificate** covering your root domain and `www` subdomain.
4. Check **Force HTTPS** to ensure all traffic is securely encrypted.

---

## 7. Financial Handover & Invoice Summary

* **Invoice Number:** `#INV-2026-1108`
* **Issuing Entity:** Prajana Business Solution
* **Client Entity:** KVS Cooper Vains Integrated Solutions
* **Standard Website Project Subtotal:** ₹14,999.00
* **Launch Handover Special Discount (~66.7%):** -₹10,000.00
* **Final Payable Handover Balance:** **₹4,999.00**
* **Payment Terms:** Payable upon handover via Bank Transfer or UPI.
* **Invoice Document Access:** Open [`public/invoice.html`](file:///d:/program/KVS%20AC/public/invoice.html) or navigate to `http://localhost:5173/invoice.html` to print or save a PDF copy.

---

*Handed over with pride by Prajana Business Solution to KVS Cooper Vains Integrated Solutions.*
