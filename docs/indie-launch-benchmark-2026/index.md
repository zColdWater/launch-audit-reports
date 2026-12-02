---
title: "2026 Indie App Launch Readiness Benchmark (N=100 Show HN Apps)"
---

# I Audited 100 Live Show HN Apps From Nov–Dec 2026: The Exact Email, Security Header & AI-Crawler Gaps Founders Miss on Launch Day

Between November 21 and December 2, 2026, I ran a strictly passive, read-only public audit across **100 live, standalone Show HN web apps** (every app had at least 5 HN points, a custom domain, and a live HTTP 200 HTML landing page).

I expected the usual suspects—missing CSP headers and forgotten sitemaps. What I actually found was a much sharper **2026 Launch Paradox**:

> **More late-2026 Show HN founders ship a hand-crafted `/llms.txt` file (36%) than enforce DMARC against email spoofing (23%), ship a Content-Security-Policy (25%), or protect their app from clickjacking (33%).**

Even more telling: among the **36** apps that went out of their way to publish `/llms.txt`, **80.6% (29/36)** do not enforce DMARC, **75.0% (27/36)** have no CSP, and **30.6% (11/36)** ship **zero of five** core HTTP security headers.

Across all 100 live launches, only **3%** pass a strict 2026 launch-readiness bar across all three pillars (all 5 core security headers + SPF & enforced DMARC + valid `/sitemap.xml` + OpenGraph title/image + JSON-LD). Even on a relaxed basic checklist (HSTS, clickjacking protection, `nosniff`, SPF, any DMARC record, `/sitemap.xml`, and `og:title` + `og:image`), only **10%** pass.

Below is the complete anonymized dataset, why hosting defaults explain most of the failures, and the exact copy-paste fixes you can drop into Caddy, Nginx, Cloudflare, Vercel, DNS, and `robots.txt` in under 10 minutes.

---

## Executive Summary (N = 100 Live Show HN Apps)

| Pillar | Check | Live Show HN Apps (N = 100) |
| :--- | :--- | ---: |
| **Transport & Security** | HTTP → HTTPS redirect on port 80 | **83%** (15% serve plaintext HTTP 200) |
| | `Strict-Transport-Security` (HSTS) | **38%** (62% missing) |
| | `Content-Security-Policy` (enforcing) | **25%** (75% missing; +2% Report-Only) |
| | Clickjacking (`X-Frame-Options` or `frame-ancestors`) | **33%** (67% unprotected) |
| | `X-Content-Type-Options: nosniff` | **43%** (57% missing) |
| | `Referrer-Policy` | **39%** (61% missing) |
| | Ship **0 of 5** core security headers | **40%** |
| | Ship **all 5 of 5** core security headers | **13%** |
| **Email Auth (DNS)** | `SPF` record present (`v=spf1`) | **69%** (91.7% among 72 MX domains) |
| | `DMARC` record present | **56%** (44% missing entirely) |
| | `DMARC` enforced (`p=quarantine` or `p=reject`) | **23%** (77% missing or `p=none`) |
| | `SPF` + enforced `DMARC` | **17%** (20.8% among 72 MX domains) |
| **AI Search & Discovery** | Valid `/robots.txt` | **77%** (4% return HTML soft-404) |
| | Allows `OAI-SearchBot` & `PerplexityBot` | **100%** (0% blocked) |
| | Blocks `GPTBot` & `ClaudeBot` | **6%** (all 6 keep AI search bots open) |
| | Genuine Markdown `/llms.txt` | **36%** (+8% HTML SPA soft-404 trap) |
| | Valid `/sitemap.xml` | **60%** (40% missing; 4% soft-404) |
| | OpenGraph `og:image` present | **68%** (32% blank social share card) |
| | Valid JSON-LD (`application/ld+json`) | **45%** (55% missing; 0% broken JSON) |
| **Composite** | Passes strict 3-pillar 2026 readiness | **3%** |

---

## Methodology & Ethics

To keep the benchmark clean, reproducible, and strictly respectful of every founder's infrastructure:

1. **Cohort selection**: Queried the public HN Algolia API (`tags=show_hn`, `points>=5`, reverse chronological from **2026-12-02** back to **2026-11-21**; median 8 HN points, max 628). Out of 600 Show HN submissions, I excluded code forges, social platforms, blogs, and shared PaaS subdomains where founders don't own apex DNS (`github.com`, `github.io`, `vercel.app`, `netlify.app`, `pages.dev`, `hf.space`, etc. — 253 skipped), non-root blog/article subpaths (91 skipped), missing/invalid URLs (8), and duplicate apex domains (1), leaving 247 standalone product candidates.
2. **Live verification**: Tested the 104 newest standalone root domains in strict reverse-chronological order until reaching **exact N = 100** live HTML apps returning HTTPS `200 OK` (4 skipped: 2 network/timeout, 1 HTTP 4xx, 1 non-HTML response).
3. **Passive, read-only public checks only**: Every check touched only standard public URLs (`GET https://<host>/`, `HEAD http://<host>/` with manual redirect, `/robots.txt`, `/sitemap.xml`, `/llms.txt`) with an explicit `ShipBastionBenchmark/1.0` User-Agent, concurrency capped at 5 domains, and public DNS `TXT`/`MX` lookups on each registrable apex domain. Zero auth attempts, zero private endpoint probes, and **zero naming-and-shaming**—every statistic below is strictly anonymized aggregate data.

---

## 1. Security Headers & HTTPS: Platform Defaults Decide Your Posture

The average Show HN app scores **1.78 out of 5** on the five baseline HTTP security headers (`HSTS`, enforcing `CSP`, clickjacking protection via `X-Frame-Options` or CSP `frame-ancestors`, `X-Content-Type-Options: nosniff`, and `Referrer-Policy`).

- **40%** ship **0 of 5** headers.
- **15%** ship **1 of 5**.
- **11%** ship **2 of 5**.
- **8%** ship **3 of 5**.
- **13%** ship **4 of 5**.
- Only **13%** ship **all 5 of 5** (and only **16%** set `Permissions-Policy`).

### The Real Culprit: Hosting Defaults

When you break security headers down by passively observed hosting/CDN provider, the pattern jumps off the page—founders almost never override their host's default response headers:

| Hosting / CDN | Domains | HSTS | CSP | Clickjacking | `nosniff` | `Referrer-Policy` | Avg Score (/5) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cloudflare** | 43 | 25.6% | 27.9% | 32.6% | 53.5% | 46.5% | **1.86** |
| **GitHub Pages (custom domain)** | 12 | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | **0.00** |
| **Vercel** | 12 | 100.0% | 16.7% | 16.7% | 25.0% | 25.0% | **1.83** |
| **Nginx (Self-hosted / VPS)** | 8 | 37.5% | 12.5% | 25.0% | 37.5% | 25.0% | **1.38** |
| **Other / Undisclosed** | 13 | 46.2% | 46.2% | 61.5% | 53.8% | 53.8% | **2.62** |

Three findings here surprised me most:

1. **15% still serve plaintext `HTTP 200` on port 80—and 12 of those 15 are on Cloudflare.**
   Across all 100 apps, **81%** issue a permanent `301`/`308` redirect to HTTPS, **2%** issue a temporary `302`/`307`, **1%** returns `400`, **1%** has port 80 unreachable, and **15%** happily answer `HTTP 200` over unencrypted HTTP. Of the 43 Cloudflare-fronted apps, **27.9% (12/43)** serve plaintext HTTP 200 because Cloudflare's **"Always Use HTTPS"** switch wasn't enabled, and **74.4% (32/43)** omit HSTS because Cloudflare leaves HSTS disabled by default.
2. **Vercel gives you HSTS for free—and almost nothing else by default.**
   **100% (12/12)** of Vercel-hosted Show HN apps emit HSTS, yet only **16.7%** set CSP or clickjacking protection, and only **25%** set `nosniff` or `Referrer-Policy`.
3. **GitHub Pages custom domains score 0.00 / 5 across the board.**
   All **12 of 12** custom-domain GitHub Pages launches emit zero of the five security headers because GitHub Pages does not allow custom HTTP response headers (and 2 of 12 hadn't toggled "Enforce HTTPS" either).
4. **`.app` and `.dev` help, but don't cover most launches.**
   **14%** of the cohort uses an HSTS-preloaded TLD (`.app` = 8, `.dev` = 6) where browsers force HTTPS regardless of headers. Even after accounting for those 14 domains, **53%** of all apps have *neither* an HSTS header *nor* a preloaded TLD—and **53%** are missing *both* HSTS and CSP simultaneously. Only **34%** emit a strong HSTS header with `max-age >= 31536000` (1 year), and just **5%** include `preload`.

### Copy-Paste Fixes (Under 2 Minutes)

**Caddy (`Caddyfile`)** — automatically redirects HTTP → HTTPS, add headers in one block:
```caddyfile
example.com {
    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        Referrer-Policy "strict-origin-when-cross-origin"
        Permissions-Policy "camera=(), microphone=(), geolocation=()"
        Content-Security-Policy "default-src 'self'; img-src 'self' data: https:; style-src 'self' 'unsafe-inline'; frame-ancestors 'none'; base-uri 'self'"
    }
    reverse_proxy 127.0.0.1:3000
}
```

**Nginx (`server` block):**
```nginx
server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name example.com;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
    add_header Content-Security-Policy "default-src 'self'; img-src 'self' data: https:; frame-ancestors 'none'; base-uri 'self'" always;
}
```

**Cloudflare (zero-code dashboard fix — also fixes GitHub Pages behind Cloudflare):**
1. **SSL/TLS → Edge Certificates**: Enable **Always Use HTTPS** (fixes plaintext HTTP 200) and **HTTP Strict Transport Security (HSTS)** (`max-age=31536000`).
2. **Rules → Transform Rules → Modify Response Header**: Add `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and your `Content-Security-Policy`.

**Vercel (`vercel.json`):**
```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" },
        { "key": "Content-Security-Policy", "value": "default-src 'self'; img-src 'self' data: https:; frame-ancestors 'none'; base-uri 'self'" }
      ]
    }
  ]
}
```
*(Tip: Start with `Content-Security-Policy-Report-Only` for 24 hours if your app loads third-party scripts/analytics, then switch to enforcing `Content-Security-Policy` once console violations are clean.)*

---

## 2. Email Deliverability & Anti-Spoofing: The `p=none` Without `rua=` Illusion

Even if you only send magic links, password resets, and Stripe/Creem receipts, unauthenticated DNS hurts inbox placement and lets anyone forge `founder@yourdomain.com`.

Here is the real public DNS state across the 100 domains:

- **SPF (`v=spf1`)**: Present on **69%** (**58%** use `~all` softfail, **9%** `-all` hardfail, **1%** `redirect`, **1%** `?all`, **31%** missing). Good news: **0%** had the classic multiple-SPF-record RFC 7208 permerror.
- **DMARC (`_dmarc.<apex>`)**:
  - **44%** have **no DMARC record at all**.
  - **33%** are set to **`p=none`** (monitor-only — **zero spoofing enforcement**).
  - **13%** enforce **`p=quarantine`**.
  - **10%** enforce **`p=reject`**.
- Combined, **77%** have no enforced DMARC policy, and only **17%** publish **both SPF and enforced DMARC**.

### It Doesn't Get Better When You Isolate Active Email Domains

You might guess the missing DMARC numbers are skewed by side projects that don't use email. They aren't.

When I isolated the **72 domains that actively publish MX records**:
- **91.7% (66/72)** have an SPF record—founders *did* touch DNS when setting up mail.
- Yet **77.8% (56/72)** still have **no DMARC enforcement** (**33.3%** missing DMARC entirely, **44.4%** parked on `p=none`).
- Only **20.8% (15/72)** of active email domains have SPF + enforced DMARC.
- By MX provider: only **2 of 15 (13.3%)** Google Workspace domains and **4 of 14 (28.6%)** Cloudflare Email Routing domains enforce DMARC.

### The Quietest Mistake in the Dataset: "Monitoring Mode" With Nobody Listening

Of the **33** domains publishing `p=none` ("monitoring mode"), **54.5% (18/33)** do **not** include a `rua=mailto:...` reporting tag.

Think about what `v=DMARC1; p=none;` without `rua=` actually does:
- It tells Gmail, Outlook, and Yahoo to **take zero action** on forged mail claiming to come from your domain.
- It tells them to **send zero aggregate reports** back to you.

It satisfies a naïve "does `_dmarc` exist?" checkbox while delivering zero protection and zero visibility.

Meanwhile, among the **28 domains without MX records** (landing pages / tools that don't receive apex mail), only **7.1% (2/28)** publish the RFC 7505 null SPF record (`v=spf1 -all`) and **25.0% (7/28)** publish enforced DMARC—leaving the other three-quarters wide open to exact-domain impersonation.

### Copy-Paste DNS Fixes

**If your domain sends email (transactional + workspace):**
1. **Week 1 (real monitoring with `rua=`)** — create a `TXT` record at `_dmarc.yourdomain.com`:
   ```txt
   v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com; adkim=r; aspf=r;
   ```
2. **Week 2 (once SPF + DKIM pass on your actual mail senders — Resend, Postmark, SES, Google Workspace):**
   ```txt
   v=DMARC1; p=quarantine; pct=100; rua=mailto:dmarc@yourdomain.com;
   ```
3. **Final locked-down posture:**
   ```txt
   v=DMARC1; p=reject; sp=reject; rua=mailto:dmarc@yourdomain.com;
   ```

**If your domain NEVER sends email (non-sending domain lockdown):**
```txt
@       TXT "v=spf1 -all"
_dmarc  TXT "v=DMARC1; p=reject; sp=reject;"
```

---

## 3. AI Search & Citation Readiness: `/llms.txt` Is Mainstream, Sitemaps & Soft-404s Lag Behind

This was the most surprising pillar in the entire late-2026 dataset.

### 1) Founders Want AI Search Citations—Almost Nobody Blocks Search Bots

| AI Crawler | Allowed | Explicitly Allowed in `robots.txt` | Blocked |
| :--- | ---: | ---: | ---: |
| `OAI-SearchBot` (ChatGPT Search) | **100%** | 12% | **0%** |
| `PerplexityBot` (Perplexity) | **100%** | 10% | **0%** |
| `GPTBot` (OpenAI training) | **94%** | 9% | **6%** |
| `ClaudeBot` (Anthropic) | **94%** | 8% | **6%** |

Look closely at the **6%** that block AI training crawlers (`GPTBot` and `ClaudeBot`): **all 6 of 6 (100%) deliberately leave `OAI-SearchBot` and `PerplexityBot` allowed.** Zero apps in the entire cohort blocked all four bots. Half of those 6 (3 domains) use Cloudflare's managed `robots.txt` rules with the newer `Content-Signal:` directive (present on **5%** of all apps); the other 3 wrote manual rules separating training from search.

Overall, **16%** explicitly name at least one AI crawler in `/robots.txt`.

### 2) `/llms.txt` Hit 36% Adoption—With an 8% SPA Soft-404 Trap

After filtering out HTML soft-404s, **36%** of Nov–Dec 2026 Show HN launches serve a real, substantive Markdown `/llms.txt` file (ranging from 1.3 KB to 32+ KB).

Equally interesting is the **SPA Soft-404 Trap** that showed up across discovery endpoints:
- **8%** of apps return **`HTTP 200 OK` with `text/html` (`<!doctype html>...`)** when you request `/llms.txt`.
- **4%** do the exact same thing on `/sitemap.xml`.
- **4%** do the exact same thing on `/robots.txt`.

Why? Catch-all client-side router rewrites (`/* -> /index.html 200`) swallow unknown static filenames instead of returning `404 Not Found`. Naive crawlers and automated graders see `200 OK` and try to parse your React/Vite shell as XML or Markdown.

### 3) Classic Machine-Readable Discovery Still Has Big Holes

Even though founders are shipping `/llms.txt` at 36%:
- **40%** still have **no valid `/sitemap.xml`** (only **60%** serve valid XML; **58%** declare `Sitemap:` in `robots.txt`; **23%** have no valid `/robots.txt` at all).
- **55%** have **no JSON-LD structured data**. Among the **45%** that ship JSON-LD, every single one had valid JSON syntax (`0%` broken parse!), led by `WebSite` (32), `Organization` (27), `SoftwareApplication` (23), `FAQPage` (13), `WebPage` (10), and `WebApplication` (6).
- **32%** are missing **`og:image`** (**80%** have `og:title`, **68%** have `og:image`, **67%** have both, **74%** have `twitter:card`, **62%** have `<link rel="canonical">`). Nearly **1 in 3** Show HN launches share a blank preview card when posted to X, Slack, Discord, or LinkedIn.
- One bright spot: **100%** had a non-empty `<title>`, **95%** had a `<meta name="description">`, and **0%** accidentally left a staging `noindex` directive on production!

### Copy-Paste Fixes

**1. Clean `/robots.txt` (welcome AI search & citations; optionally block training):**
```txt
User-agent: *
Allow: /

# Explicitly welcome AI search & citation bots
User-agent: OAI-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /

# Optional: uncomment to opt out of model training while keeping search open
# User-agent: GPTBot
# Disallow: /
# User-agent: ClaudeBot
# Disallow: /

Sitemap: https://yourdomain.com/sitemap.xml
```

**2. Minimal `SoftwareApplication` JSON-LD block (drop inside `<head>`):**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Your App Name",
  "applicationCategory": "DeveloperApplication",
  "operatingSystem": "Web",
  "url": "https://yourdomain.com",
  "description": "One-sentence factual description of what your app does."
}
</script>
```

**3. Fix SPA Soft-404s on static discovery files (exclude `.txt` and `.xml` from your `index.html` fallback):**
```nginx
# Nginx: return real 404 for missing .txt/.xml instead of index.html
location ~* \.(txt|xml)$ {
    try_files $uri =404;
}
```
On Vercel (`vercel.json`), use a negative lookahead rewrite so missing files return 404:
```json
{
  "rewrites": [
    { "source": "/((?!robots\\.txt|sitemap\\.xml|llms\\.txt).*)", "destination": "/index.html" }
  ]
}
```

---

## Run These Checks on Your Own Domain Right Now (30 Seconds)

You don't need any paid tool to verify the exact checks from this benchmark—run these five read-only commands in your own terminal:

```bash
# 1. Verify HTTP -> HTTPS redirect (look for 301/308 -> https://)
curl -sI http://yourdomain.com | grep -iE '^(http/|location:)'

# 2. Check the 5 core HTTP security headers
curl -sI https://yourdomain.com | grep -iE '^(strict-transport-security|content-security-policy|x-frame-options|x-content-type-options|referrer-policy|permissions-policy):'

# 3. Check SPF and DMARC in public DNS
dig +short TXT yourdomain.com | grep -i 'v=spf1'
dig +short TXT _dmarc.yourdomain.com

# 4. Check robots.txt, sitemap.xml, and llms.txt status + Content-Type (watch for text/html soft-404s!)
for p in robots.txt sitemap.xml llms.txt; do
  echo "=== /$p ==="
  curl -sI "https://yourdomain.com/$p" | grep -iE '^(http/|content-type:)'
done
```

---

*If you'd rather automate this full read-only pre-launch audit (plus exposed client-side key checks, CVE hints, and paste-ready fixes) in one click or directly from Cursor/Claude, we built [ShipBastion](https://shipbastion.com) for exactly this—free instant browser check at `https://shipbastion.com` and a live MCP endpoint at `https://api.shipbastion.com/mcp`.*
