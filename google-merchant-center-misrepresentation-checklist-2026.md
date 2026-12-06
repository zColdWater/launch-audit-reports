# Google Merchant Center Misrepresentation Suspension Checklist (2026): 18 Read-Only Storefront Checks Before You Request a Review

> **Last updated:** December 2026 · **Applies to:** Shopify, WooCommerce, BigCommerce, Magento, Wix, Squarespace, and custom headless storefronts running Google Merchant Center (GMC) / Google Shopping Free Listings & Shopping Ads.
>
> **Run all 18 read-only storefront checks automatically in ~15 seconds (free, zero login, never touches cart or checkout):** [CartVerdict Storefront Pre-Audit](https://cartverdict.shipbastion.com/?utm_source=github_pages&utm_medium=guide&utm_campaign=gmc_checklist_2026) · **Free 500×500 px Image Checker (2027-01-31 Deadline):** [CartVerdict Image Check](https://cartverdict.shipbastion.com/tools/image-500-check?utm_source=github_pages&utm_medium=guide&utm_campaign=gmc_checklist_2026) · **HTML Edition:** [GitHub Pages Guide](https://zcoldwater.github.io/launch-audit-reports/google-merchant-center-misrepresentation-checklist-2026/)

A Google Merchant Center **Misrepresentation** suspension rarely comes with a line-by-line diff. Google's automated classifiers and human reviewers evaluate your live public storefront as a whole — comparing your announcement bar against `/policies/shipping-policy`, your footer return badge against `/policies/refund-policy`, your visible product price and buy button against `schema.org/Product` JSON-LD, and your storefront business identity against the Business Info inside Merchant Center.

Clicking **"Request review"** before fixing every contradiction burns a review slot and triggers escalating cooldown windows (often 7 days, then 14+ days, then prolonged lockouts). Work through all **18 read-only storefront checks** below — and run the copy-paste `curl` + `jq` verification commands — *before* you submit your appeal.

---

## Table of Contents

1. [Why You Should Audit Before Clicking "Request Review"](#1-why-you-should-audit-before-clicking-request-review)
2. [The 18 Read-Only Pre-Appeal Storefront Checks](#2-the-18-read-only-pre-appeal-storefront-checks)
   - [Phase 1: Pricing, Shipping & Return Consistency (Checks 1–4)](#phase-1-pricing-shipping--return-consistency-checks-14)
   - [Phase 2: Business Identity, Contact & Footer Trust Signals (Checks 5–9)](#phase-2-business-identity-contact--footer-trust-signals-checks-59)
   - [Phase 3: Crawlability, HTTPS, Policy Links & Images (Checks 10–14)](#phase-3-crawlability-https-policy-links--images-checks-1014)
   - [Phase 4: Anti-Deception Signals & Mobile UX (Checks 15–18)](#phase-4-anti-deception-signals--mobile-ux-checks-1518)
3. [Copy-Paste `curl` + `jq` Self-Audit Commands](#3-copy-paste-curl--jq-self-audit-commands)
   - [3.1 Inspect `application/ld+json` Product Price, Currency & Stock](#31-inspect-applicationldjson-product-price-currency--stock)
   - [3.2 Audit `/policies/*` HTTP Status Codes, Redirects & Mixed Content](#32-audit-policies-http-status-codes-redirects--mixed-content)
   - [3.3 Verify `robots.txt` Google Shopping Crawler Access](#33-verify-robotstxt-google-shopping-crawler-access)
   - [3.4 Check Shopify / WooCommerce Order Email DMARC & SPF Auth](#34-check-shopify--woocommerce-order-email-dmarc--spf-auth)
4. [Automate All 18 Checks in 15 Seconds with CartVerdict](#4-automate-all-18-checks-in-15-seconds-with-cartverdict)
5. [What to Document Before Submitting Your GMC Review Request](#5-what-to-document-before-submitting-your-gmc-review-request)
6. [General Storefront Security & Transactional Email Deliverability (DMARC)](#6-general-storefront-security--transactional-email-deliverability-dmarc)

---

## 1. Why You Should Audit Before Clicking "Request Review"

Merchant Center reviewers and automated policy bots do not read your internal Shopify admin notes. They crawl your **public, unauthenticated storefront HTML** (homepage, announcement bar, header, footer, policy URLs, contact/about pages, and sampled product detail pages) and cross-check what they find against your product feed and Merchant Center settings.

The highest-frequency suspension triggers fall into six concrete failure modes:

| Failure Mode | Real Storefront Example | Why GMC Flags It |
| :--- | :--- | :--- |
| **Shipping contradiction** | Announcement bar promises `"Free Shipping on All Orders"`, while `/policies/shipping-policy` says `"Shipping rates calculated at checkout"` or `"Free over $75"` | Misleading checkout cost promise; conflicts with GMC shipping settings |
| **Return window mismatch** | Footer badge says `"30-Day Easy Returns"`, while product page tab or `/policies/refund-policy` says `"14 days from delivery"` | Conflicting buyer terms across public storefront surfaces |
| **Weak or mismatched business identity** | Missing physical street address, PO box or shared registered-agent farm, `@gmail.com` support address, or policy naming an older LLC | Fails transparency & verifiable merchant identity requirements |
| **Broken / placeholder policy pages** | Footer link to `/policies/refund-policy` returns `404` or `#`, leftover `[INSERT ADDRESS]` / Dawn theme demo copy, active `http://` mixed content, no pre-checkout payment icons | Incomplete checkout disclosure & unreliable storefront hygiene |
| **Product JSON-LD vs. DOM drift** | Visible page shows `$49.00` (or `Sold Out`), while `application/ld+json` `schema.org/Product` outputs `59.00`, wrong `priceCurrency`, or `InStock` | Automated price/availability mismatch disapprovals escalating into misrepresentation |
| **Synthetic urgency & perpetual sales** | `Math.random()` viewer counters (`"27 people viewing right now"`), resetting fake countdown timers, or 60–100% of catalog permanently showing struck-through compare-at prices | Manipulative dark patterns & fictitious reference pricing |

---

## 2. The 18 Read-Only Pre-Appeal Storefront Checks

Every check below mirrors what an automated read-only reviewer inspects across your public pages — zero store login, never adding to cart, never touching checkout.

### Phase 1: Pricing, Shipping & Return Consistency (Checks 1–4)

#### Check 1 — Shipping Policy Completeness & Banner Parity
- **What fails:** Your announcement bar or header advertises `"Free Shipping"` (or `"Free shipping over $50"`), while `/policies/shipping-policy` says `"Shipping charges are calculated at checkout"`, states a different threshold (`$75`), or omits required operational details.
- **Exact pass criteria:**
  1. A dedicated Shipping Policy is linked in your global footer and returns `HTTP 200`.
  2. Every shipping claim in your announcement bar, header, product pages, and `/policies/shipping-policy` uses the **exact same rule, threshold, currency, and eligible regions**.
  3. Your shipping policy explicitly states all four elements:
     - **Handling / processing time** (e.g., `"Orders are processed within 1–2 business days, Monday–Friday, with a 2:00 PM EST cut-off"`).
     - **Transit / delivery time** (e.g., `"Standard US ground delivery takes 3–5 business days after dispatch"`).
     - **Shipping costs** (exact flat rate, free-shipping threshold, or clear explanation of real-time carrier rates).
     - **Countries / regions served** (including any exclusions such as Alaska, Hawaii, PO boxes, or APO/FPO).
  4. Your **Merchant Center > Shipping & returns** settings match your storefront shipping policy dollar-for-dollar and day-for-day.

#### Check 2 — Return & Refund Window Consistency
- **What fails:** Your footer trust bar says `"30-Day Money-Back Guarantee"`, a product-page accordion says `"14-day returns"`, and `/policies/refund-policy` says `"Returns accepted within 21 days"` — or the policy never states a concrete number of days at all.
- **Exact pass criteria:**
  1. Search your entire theme (announcement bar, footer snippets, PDP tabs, FAQ page, and `/policies/refund-policy`) for every mention of `return`, `refund`, `exchange`, and `days`.
  2. Standardize on **one single return window in days** across every surface and inside GMC's **Shipping & returns > Return policies**.
  3. Explicitly state: item condition requirements (unopened vs. gently used), who pays return shipping (merchant vs. customer), any restocking fee (`$0` / none if no fee), refund processing time (e.g., `"5–7 business days to original payment method"`), and the exact return address or RMA instruction.

#### Check 3 — `schema.org/Product` JSON-LD vs. Visible DOM Parity
- **What fails:** Google's crawler (`Storebot-Google`) compares your product feed and your page's `application/ld+json` `Product` block against the visible price, currency, and availability button rendered to shoppers. Common causes of drift:
  - A currency-converter or discount app rewrites the visible DOM price (`$39.00`) while the theme's Liquid/PHP JSON-LD still outputs the base variant price (`49.00`) or wrong `priceCurrency`.
  - A hard-coded `"availability": "https://schema.org/InStock"` remains in JSON-LD even when the buy button shows `"Sold Out"` or `"Unavailable"`.
  - Invalid JSON syntax (unescaped quotes in product descriptions) breaks the entire JSON-LD block.
- **Exact pass criteria:**
  1. Valid, parseable `application/ld+json` `Product` (or `ProductGroup`) markup on every product detail page.
  2. `offers.price` (for the default selected variant) matches the visible primary price on the page.
  3. `offers.priceCurrency` (ISO 4217, e.g., `USD`, `EUR`, `GBP`) matches the visible displayed currency.
  4. `offers.availability` dynamically tracks the selected variant's real stock (`InStock` vs. `OutOfStock` / `PreOrder`).

#### Check 4 — Product Page Essentials (Visible Price & Buy Button)
- **What fails:** Landing pages reached from Shopping ads hide the price behind a `"Request Quote"` or login wall, render the price only after user interaction, or lack a clear, functional buy / add-to-cart (or explicit `Sold Out`) state in the primary product summary.
- **Exact pass criteria:**
  - Every product page displays an unambiguous visible price (with currency) and an active **Add to Cart / Buy Now** button (or clear **Out of Stock / Sold Out** label matching JSON-LD) directly in the main product area without requiring account registration.

---

### Phase 2: Business Identity, Contact & Footer Trust Signals (Checks 5–9)

#### Check 5 — Real Physical Business Address Quality
- **What fails:** No physical address anywhere on the storefront; using only a **PO Box**; using a widely flagged **shared virtual-office / registered-agent farm** (e.g., mass-shared incorporation suite addresses used by thousands of shell LLCs); or leaving placeholder addresses (`123 Main St, Anytown, USA`).
- **Exact pass criteria:**
  - Publish your real, verifiable physical business street address (office, studio, warehouse, or fulfillment location) in your footer, `/pages/contact`, and `/policies/contact-information`.
  - Match the exact street address, suite number, city, postal code, and country registered in **Google Merchant Center > Business info**.

#### Check 6 — Contact Completeness (Domain Email, Phone & Support Hours)
- **What fails:** Only a bare contact form with no email or phone; using a free webmail inbox (`mystore123@gmail.com`, `@yahoo.com`, `@outlook.com`); leftover placeholder emails (`info@example.com`, `support@yourstore.com`) or placeholder phone numbers (`555-555-0199`, `123-456-7890`).
- **Exact pass criteria:**
  - Dedicated Contact page linked in header/footer returning `HTTP 200`.
  - Working **domain-matched support email** (e.g., `support@yourstore.com`) with valid MX records.
  - Working **business phone number** formatted clearly (matching your GMC Business Info phone where applicable).
  - At least one interactive/structured support channel: a working contact form, live support widget, or explicit **business hours / response-time SLA** (e.g., `"Mon–Fri, 9:00 AM – 5:00 PM EST · Replies within 1 business day"`).

#### Check 7 — Brand & Legal-Entity Consistency
- **What fails:** Your homepage header says **Acme Outdoor Gear**, your footer copyright says `© 2026 BrightSky Ventures LLC`, `/policies/privacy-policy` still references a previously abandoned dropshipping store name from a cloned Shopify template, and `og:site_name` disagrees with JSON-LD `Organization.name`.
- **Exact pass criteria:**
  - Use **one clear brand name and (if operating under a parent LLC/Corp) state the DBA relationship explicitly** (e.g., `"Acme Outdoor Gear, operated by BrightSky Ventures LLC"`).
  - Audit homepage `<title>`, `og:site_name`, JSON-LD `Organization`, footer copyright, `/pages/about`, `/pages/contact`, Terms of Service, Privacy Policy, Refund Policy, and Shipping Policy so zero stale or conflicting company names remain.

#### Check 8 — Substantive About / Business Identity Page
- **What fails:** No About / Our Story page linked from header or footer, or a generic 30-word AI-generated stub (`"We are passionate about bringing you the best products at amazing prices"`).
- **Exact pass criteria:**
  - Publish a real About page (at least 100–250+ words, linked in your main navigation or footer) explaining **who runs the business, where you are based, how products are sourced or manufactured, and how orders are fulfilled**.

#### Check 9 — Footer Trust Signals & Pre-Checkout Payment Methods
- **What fails:** Missing Privacy Policy or Terms of Service links in the footer; accepted payment methods are hidden until a user enters `/checkout`; social media icons in the footer link to `#`, `https://instagram.com/` (root domain), or default theme profiles (`@shopify`).
- **Exact pass criteria:**
  - Footer links directly to **Privacy Policy**, **Terms of Service**, **Shipping Policy**, **Refund Policy**, and **Contact**.
  - Clearly display **accepted payment methods before checkout** (footer payment icons or text: Visa, Mastercard, American Express, PayPal, Apple Pay, Google Pay, Shop Pay, etc.) — and only show payment logos you actually accept at checkout.
  - Remove any unused social icons; ensure every remaining social icon resolves to your real active brand profile (`HTTP 200`).

---

### Phase 3: Crawlability, HTTPS, Policy Links & Images (Checks 10–14)

#### Check 10 — Google Crawler Access (`robots.txt`)
- **What fails:** Overzealous anti-scraper rules, staging leftovers (`Disallow: /`), or CDN/WAF challenges block `Googlebot`, `Storebot-Google`, `AdsBot-Google`, or `Googlebot-Image` from reading `/`, `/products/*`, `/collections/*`, or `/policies/*`.
- **Exact pass criteria:**
  - `https://yourstore.com/robots.txt` returns `HTTP 200` with `Content-Type: text/plain`.
  - None of `Googlebot`, `Storebot-Google`, `AdsBot-Google`, or `Googlebot-Image` are blocked from crawling your homepage, product pages, policy pages, or product image CDN paths.
  - Make sure your store is **not password-protected** (`/password` storefront lock disabled) before requesting review.

#### Check 11 — Full HTTPS, Mixed-Content Hygiene & HTTP 200 Policy Links
- **What fails:** Plain `http://` fails to 301-redirect to `https://`; expired or incomplete TLS certificate chain; active mixed-content (`http://` scripts, stylesheets, iframes, or form actions) or passive `http://` image URLs on HTTPS pages; footer policy links returning `404`/`500` or pointing to dead anchors (`href="#"` or `javascript:void(0)`).
- **Exact pass criteria:**
  - `http://yourstore.com/` permanently redirects (`301`/`308`) to `https://yourstore.com/`.
  - Zero active or passive `http://` asset URLs in rendered HTML.
  - Every single policy link in your footer and header resolves cleanly with **`HTTP 200`** to real, non-empty policy text (not an empty stub or soft-404).

#### Check 12 — Zero Leftover Template & Placeholder Text
- **What fails:** Live pages still contain `Lorem ipsum`, `"Share information about your brand with your customers"`, `"Example product title"`, `"[Insert return address]"`, `"[LINK TO REFUND POLICY]"`, or unedited Shopify/WooCommerce theme demo sections.
- **Exact pass criteria:**
  - Grep/scan your homepage, policy pages, contact page, about page, and sampled PDPs for brackets (`[Insert`, `[Your`), `lorem ipsum`, `example.com`, and theme demo copy. Delete or replace every instance.

#### Check 13 — Product Images ≥ 500 × 500 px (Mandatory Deadline: `2027-01-31`)
- **What fails:** Main product images in `JSON-LD Product.image`, `og:image`, or your GMC feed are smaller than **500 × 500 px** (or served as unsupported `.svg` files, or resized via a `?width=300` query parameter in your theme's structured data).
- **Why this matters in 2026:** Google began surfacing Merchant Center warnings for sub-500px product images in **April 2026** ahead of hard enforcement on **January 31, 2027**. Fixing low-resolution images now prevents mass item disapprovals and review delays.
- **Exact pass criteria:**
  - Every primary product image is a raster format (`JPEG`, `PNG`, `WebP`, `GIF`) measuring at least **500 × 500 px** (Google recommends 800 × 800 px+ without promotional text overlays or watermarks).
  - Verify your theme's JSON-LD `Product.image` outputs the full-resolution image URL — not a `300x300` thumbnail variant.

#### Check 14 — No Off-Site Product Redirects, Marketplace Buy Links or Foreign Canonicals
- **What fails:** Product URLs 301/302-redirect shoppers to another domain; buy buttons send visitors to Amazon, Etsy, eBay, AliExpress, or an affiliate checkout; or `<link rel="canonical">` on product pages points to a different domain.
- **Exact pass criteria:**
  - Product landing pages stay on your verified GMC domain, complete checkout on your domain (or your standard platform checkout like Shopify Checkout), and declare self-referencing canonical URLs on your own domain.

---

### Phase 4: Anti-Deception Signals & Mobile UX (Checks 15–18)

#### Check 15 — Perpetual Compare-At / Strikethrough Discount Ratio
- **What fails:** 60% to 100% of your sampled catalog permanently shows a struck-through `"Compare at"` price (e.g., `~~$149.00~~ $49.00` on every item in the store, especially lingering months after BFCM or holiday promos).
- **Why GMC flags it:** When nearly every item is perpetually "on sale", the compare-at price stops representing a bona fide recent selling price — triggering deceptive pricing / misrepresentation flags.
- **Exact pass criteria:**
  - Keep struck-through compare-at pricing to genuine, time-bound promotions (aim well below **60%** of your visible catalog, and never permanently mark 80–100% of products 70% off).
  - In Shopify: open **Products > Bulk edit**, add the **Compare-at price** column, and clear stale compare-at prices on products that have not genuinely sold at the higher price recently.

#### Check 16 — No Synthetic Urgency (Fake Counters, Scarcity Timers or Sales Pop-Ups)
- **What fails:** Theme scripts or third-party conversion apps generate fake `"19 people are viewing this product right now"` badges using `Math.random()` or `min_viewers` / `max_viewers` config ranges, print hardcoded static viewer counts in cached HTML, run perpetually resetting countdown timers (`"Offer ends in 04:59"` every reload), or fire fabricated `"Sarah from Austin just bought..."` pop-ups.
- **Exact pass criteria:**
  - Uninstall or completely disable randomized viewer counters, fake stock scarcity widgets, resetting countdown clocks, and synthetic sales-pop apps.
  - Only display real inventory counts backed by live warehouse stock and genuine dated promotions with real end times.

#### Check 17 — No Unsubstantiated Medical, Financial or "Guaranteed Results" Claims
- **What fails:** Product descriptions, homepage banners, or headlines contain claims like `"miracle cure"`, `"clinically proven"` (without cited peer-reviewed evidence), `"FDA approved"` (on unregulated supplements/cosmetics), `"100% guaranteed results"`, or `"eliminates anxiety/pain overnight"`.
- **Exact pass criteria:**
  - Remove absolute, medical, diagnostic, or unverifiable superlative claims from your storefront copy, titles, and image overlays. Describe verifiable materials, specifications, dimensions, and intended everyday use.

#### Check 18 — Clean Mobile Viewport & No Content-Blocking Overlays
- **What fails:** Missing `<meta name="viewport" content="width=device-width, initial-scale=1">`, fixed desktop-width viewport tags (`width=1024`), or aggressive full-screen newsletter/spin-wheel/age-gate overlays that obscure product pricing and buy buttons immediately on load.
- **Exact pass criteria:**
  - Responsive `<meta name="viewport" content="width=device-width, initial-scale=1">` present on every page.
  - Delay or remove intrusive full-screen interstitials on product landing pages so shoppers and Google's rendering bots see product image, title, price, and buy button immediately above the fold on mobile.

---

## 3. Copy-Paste `curl` + `jq` Self-Audit Commands

Run these strictly read-only terminal commands against your live storefront before requesting a Merchant Center review. Works on macOS and Linux with standard `curl`, `perl`, `dig`, and `jq`.

### 3.1 Inspect `application/ld+json` Product Price, Currency & Stock

Extract every `schema.org/Product` / `ProductGroup` JSON-LD block from a live product page and compare `price`, `priceCurrency`, `availability`, and `image` directly against what shoppers see in the browser:

```bash
PRODUCT_URL="https://yourstore.com/products/example-item"

curl -sL -A "Mozilla/5.0 (compatible; StoreAudit/1.0)" "$PRODUCT_URL" \
  | perl -0777 -ne 'while (/<script\b[^>]*type=["\x27]application\/ld\+json["\x27][^>]*>(.*?)<\/script>/gis) { print "$1\n" }' \
  | jq -r '
      .. | objects
      | select((."@type"? // "" | tostring) | test("Product"))
      | {
          name,
          image: (if (.image | type) == "array" then .image[0] else .image end),
          offers: (
            [ .offers | if type == "array" then .[] else . end ]
            | map({
                price: (.price // .lowPrice),
                priceCurrency,
                availability
              })
          )
        }
    '
```

**What to verify in the output:**
- If `jq` throws a parse error, your theme or SEO app is emitting **invalid JSON-LD** (Google ignores broken JSON-LD blocks).
- Confirm `offers[].price` and `offers[].priceCurrency` match the **exact visible price and currency** on `$PRODUCT_URL`.
- Confirm `offers[].availability` is `OutOfStock` whenever the visible button says **Sold Out** — never hard-coded `InStock`.
- Confirm `image` does **not** end in a small thumbnail resize param like `?width=300` or `_300x300.jpg` (must be **≥ 500 × 500 px** before `2027-01-31`).

### 3.2 Audit `/policies/*` HTTP Status Codes, Redirects & Mixed Content

Verify HTTP -> HTTPS redirection, check every standard policy and info endpoint for `HTTP 200` (zero `404`/`500` dead links), and scan homepage HTML for insecure `http://` asset URLs:

```bash
DOMAIN="yourstore.com"

echo "=== 1) HTTP -> HTTPS Redirect Check ==="
curl -sI "http://${DOMAIN}/" | grep -iE '^(http/|location:)'

echo "=== 2) Policy & Trust Page HTTP Status Codes ==="
for path in \
  /policies/shipping-policy \
  /policies/refund-policy \
  /policies/privacy-policy \
  /policies/terms-of-service \
  /policies/contact-information \
  /pages/contact \
  /pages/about-us; do
  code=$(curl -sL -o /dev/null -w "%{http_code} -> %{url_effective}" "https://${DOMAIN}${path}")
  printf "%-32s %s\n" "$path" "$code"
done

echo "=== 3) Insecure http:// Mixed-Content Asset Check (Homepage) ==="
curl -sL "https://${DOMAIN}/" \
  | grep -oiE '(src|href|action)=["\x27]http://[^"\x27 ]+' \
  | grep -viE '(schema\.org|w3\.org|xmlns)' \
  | sort -u | head -n 20
```

*(Note: WooCommerce/BigCommerce stores may use `/shipping-policy/`, `/refund-policy/`, `/contact/`, or `/about/` — replace the paths in the loop with the exact footer links emitted by your storefront.)*

### 3.3 Verify `robots.txt` Google Shopping Crawler Access

Confirm `robots.txt` returns `HTTP 200` and does not block `Googlebot`, `Storebot-Google`, `AdsBot-Google`, or `Googlebot-Image`:

```bash
DOMAIN="yourstore.com"

curl -sD - "https://${DOMAIN}/robots.txt" | head -n 12
echo "--- Crawler Rules ---"
curl -sL "https://${DOMAIN}/robots.txt" \
  | grep -iE '^(user-agent|disallow|allow|crawl-delay):' \
  | head -n 60
```

### 3.4 Check Shopify / WooCommerce Order Email DMARC & SPF Auth

Shopify, WooCommerce, and Klaviyo merchants frequently overlook email authentication: when your store domain has **no `_dmarc` TXT record** or leaves DMARC stuck at `p=none`, order confirmations, shipping tracking emails, and support replies land in Gmail/Yahoo spam — driving chargebacks and negative customer reviews that also hurt Merchant Center trust scores. Check your DNS in 5 seconds:

```bash
DOMAIN="yourstore.com"
dig +short TXT "$DOMAIN" | grep -i "v=spf1"
dig +short TXT "_dmarc.${DOMAIN}"
dig +short MX "$DOMAIN"
```

---

## 4. Automate All 18 Checks in 15 Seconds with CartVerdict

Manual spot-checking catches obvious bugs, but contradictions hide across announcement bars, footer badges, five different policy pages, inline theme scripts (`Math.random()`), and resized JSON-LD image URLs.

Run a **free 15-second read-only 18-check storefront audit** with zero login — it honors `robots.txt` and never logs in, adds to cart, or touches checkout:

- **Free 18-Check Storefront Pre-Audit:** [https://cartverdict.shipbastion.com/](https://cartverdict.shipbastion.com/?utm_source=github_pages&utm_medium=guide&utm_campaign=gmc_checklist_2026)
- **Free 500 × 500 px Product Image Checker (`2027-01-31` deadline):** [https://cartverdict.shipbastion.com/tools/image-500-check](https://cartverdict.shipbastion.com/tools/image-500-check?utm_source=github_pages&utm_medium=guide&utm_campaign=gmc_checklist_2026)

**What you get immediately for free:**
- Your overall misrepresentation risk score across all 18 read-only checks.
- Your top 3 highest-severity issues with verbatim page quotes and concrete fix steps, plus the full summary of every remaining check.

**Optional paid plans (when you need ongoing evidence & drift monitoring):**
- **Monitor (`$29/mo`, 1 store):** Full evidence pack with exact page quotes and fix steps for every finding, daily automated re-scans with drift alerts when a theme edit or promo banner re-introduces a contradiction, a timestamped **"What We Fixed" change-log PDF** for your review request, and 500 × 500 px image monitoring.
- **Pro (`$49/mo`, up to 3 stores):** Everything in Monitor across up to 3 storefronts, with separate evidence timelines and PDFs per store plus priority support.

> *Transparency note: CartVerdict is independent read-only audit software, not affiliated with or endorsed by Google or Shopify. No tool can guarantee reinstatement — the goal is eliminating verifiable storefront contradictions before you use a review request.*

---

## 5. What to Document Before Submitting Your GMC Review Request

Before clicking **Request review** in Google Merchant Center:

1. **Re-scan after every fix** so all 18 read-only checks pass with zero high-severity contradictions remaining.
2. **Verify GMC Settings Parity** inside Merchant Center:
   - **Business info:** Legal name, physical street address, verified phone number, and support email match your public `/pages/contact` and footer verbatim.
   - **Shipping & returns:** Handling days, transit days, free-shipping threshold, and return window match `/policies/shipping-policy` and `/policies/refund-policy` verbatim.
   - **Product feed:** Re-fetch your primary feed so updated prices, stock statuses, and ≥ 500 × 500 px images propagate before review.
3. **Keep a timestamped change log** of every contradiction you resolved (exact before/after URLs, cleared compare-at prices, removed urgency scripts, updated policy text) in case you escalate to Google Support.

---

## 6. General Storefront Security & Transactional Email Deliverability (DMARC)

Google Merchant Center compliance covers storefront policy transparency — but modern ecommerce domains also fail **HTTP security headers**, **client-side JS secret hygiene**, and **SPF / DKIM / DMARC email authentication** (causing Shopify/WooCommerce order receipts and support replies to drop into spam folders).

- **Empirical Security & Email Auth Benchmark:** See how 100 newly launched web apps scored on HTTP security headers, SPF/DMARC enforcement, and AI crawler readiness at **[ShipBastion 100-App Launch Benchmark](https://shipbastion.com/benchmarks/100-indie-apps)**.
- **Step-by-Step DMARC Playbook:** Move your store's transactional email from `p=none` to `p=reject` without breaking Shopify, Klaviyo, Resend, Postmark, or Google Workspace in our [2026 DMARC `p=none` to `p=reject` Guide](https://zcoldwater.github.io/launch-audit-reports/dmarc-spf-dkim-saas-guide-2026/).
- **Free Live DNS & Security Diagnostics:** Check SPF 10-lookup limits, DMARC `p=reject`, and security headers free at [Launch Audit Reports Hub](https://zcoldwater.github.io/launch-audit-reports/).
