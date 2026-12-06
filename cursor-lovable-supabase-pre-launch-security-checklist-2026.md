# Cursor + Lovable + Supabase Pre-Launch Security Checklist (2026)

> **Last updated:** December 2026 · **Applies to:** Cursor, Lovable, Bolt, v0, Next.js (App Router), Vite/React SPAs, Supabase (PostgreSQL, PostgREST, Auth, Storage, Realtime, Edge Functions), Vercel, Netlify, and Cloudflare Pages.
>
> **Run an automated passive audit in 10 seconds:** [ShipBastion Web Scanner](https://shipbastion.com) · **Free Live Tools:** [Supabase RLS Checker](https://shipbastion.com/tools/supabase-rls-checker) · [SourceMap Checker](https://shipbastion.com/tools/sourcemap-checker) · **Benchmark:** [100 Indie Apps Study](https://shipbastion.com/benchmarks/100-indie-apps) · **4-Min Video Walkthrough:** [Cursor & Lovable Security Fixes on YouTube](https://www.youtube.com/watch?v=_JVPpd24szI) · **CI/CD Gate:** [`zColdWater/shipbastion-action@v1`](https://github.com/zColdWater/shipbastion-action) · **Cursor / Claude MCP:** [`https://api.shipbastion.com/mcp`](https://github.com/zColdWater/shipbastion-mcp)

Shipping a full-stack SaaS with **Cursor**, **Lovable**, and **Supabase** now takes hours instead of months — which means security mistakes that used to surface during multi-week code reviews now go straight to production. In our passive 2026 audits across [100 live Show HN launches](https://shipbastion.com/benchmarks/100-indie-apps) ([raw GitHub Pages dataset](https://zcoldwater.github.io/launch-audit-reports/indie-launch-benchmark-2026/)) and [55 freshly shipped AI-built web apps](https://zcoldwater.github.io/launch-audit-reports/vibe-security-2026/), **75% shipped without an enforcing Content-Security-Policy**, **40% emitted 0 of 5 baseline HTTP security headers**, **20% exposed live Supabase backends**, and **3.6% leaked client-side secret keys** in public JavaScript bundles.

Every check below is **read-only, non-destructive**, and includes the exact **PostgreSQL SQL**, **`curl`**, or **`dig`** command needed to verify and fix your own app before launch.

---

## Table of Contents

1. [Supabase PostgreSQL RLS, Views, RPCs, Storage & Realtime Audit (SQL + `curl`)](#1-supabase-postgresql-rls-views-rpcs-storage--realtime-audit)
2. [Lovable (`VITE_*`) & Cursor (`NEXT_PUBLIC_*`) Bundle Secrets, Source Maps & Edge Functions (`curl`)](#2-lovable-vite_-and-cursor-next_public_-bundle-secrets-source-maps--edge-functions)
3. [Production Security Headers, Supabase-Safe CSP, CORS & Dotfiles (`curl` + Configs)](#3-production-security-headers-supabase-safe-csp-cors--dotfiles)
4. [Supabase Auth Custom SMTP & Email DNS (`SPF` / `DKIM` / `DMARC`) (`dig`)](#4-supabase-auth-custom-smtp--email-dns-spf-dkim-dmarc)
5. [AI Search Visibility (`/llms.txt` & `robots.txt`) Without Lovable/Vite SPA Soft-404s (`curl`)](#5-ai-search-visibility-llmstxt--robotstxt-without-spa-soft-404s)
6. [Drop-In `.cursor/rules/supabase-security.mdc` Guardrail](#6-drop-in-cursorrulessupabase-securitymdc-guardrail)
7. [Automate Every PR in 5 Lines (GitHub Actions + Cursor MCP)](#7-automate-every-pr-in-5-lines-github-actions--cursor-mcp)

---

## 1. Supabase PostgreSQL RLS, Views, RPCs, Storage & Realtime Audit

When Lovable or Cursor creates a table in the `public` schema, PostgREST immediately exposes it at `https://<project-ref>.supabase.co/rest/v1/<table>`. Anyone holding your browser-visible `anon` / publishable key can query or mutate every table that lacks strict Row Level Security (RLS).

### 1.1 Run the 5-in-1 Supabase SQL Security Audit

Paste this read-only diagnostic query into the **Supabase SQL Editor** before launch. Every single section should return **0 unexpected rows**:

```sql
-- 1) Public tables with RLS DISABLED (CRITICAL: anyone with anon key can read/write)
SELECT schemaname, tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public'
  AND rowsecurity = false
ORDER BY tablename;

-- 2) Tables with RLS enabled, OR overly permissive policies (USING (true) / WITH CHECK (true) on public/anon)
SELECT schemaname, tablename, policyname, roles, cmd, qual, with_check
FROM pg_policies
WHERE schemaname = 'public'
  AND (
    coalesce(qual, '') ~* '^\s*\(?\s*true\s*\)?\s*$'
    OR coalesce(with_check, '') ~* '^\s*\(?\s*true\s*\)?\s*$'
  )
ORDER BY tablename, policyname;

-- 3) Public views that bypass RLS (PostgreSQL views default to security_invoker = false!)
SELECT n.nspname AS schema_name,
       c.relname AS view_name,
       coalesce(c.reloptions, ARRAY[]::text[]) AS options
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public'
  AND c.relkind = 'v'
  AND NOT ('security_invoker=true' = ANY(coalesce(c.reloptions, ARRAY[]::text[])))
  AND NOT ('security_invoker=on' = ANY(coalesce(c.reloptions, ARRAY[]::text[])));

-- 4) SECURITY DEFINER RPC functions exposed to anon/authenticated without pinned search_path
SELECT n.nspname AS schema_name,
       p.proname AS function_name,
       pg_get_function_identity_arguments(p.oid) AS args,
       p.proconfig AS config
FROM pg_proc p
JOIN pg_namespace n ON n.oid = p.relnamespace
WHERE n.nspname = 'public'
  AND p.prosecdef = true
  AND (p.proconfig IS NULL OR NOT EXISTS (
    SELECT 1 FROM unnest(p.proconfig) cfg WHERE cfg LIKE 'search_path=%'
  ));

-- 5) Public Supabase Storage buckets & Realtime-published tables
SELECT id, name, public, file_size_limit, allowed_mime_types
FROM storage.buckets
WHERE public = true;

SELECT pubname, schemaname, tablename
FROM pg_publication_tables
WHERE pubname = 'supabase_realtime'
ORDER BY tablename;
```

### 1.2 Fix Patterns (Copy-Paste SQL)

```sql
-- Enable RLS + strict tenant isolation using (select auth.uid()) for planner caching
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;

DROP POLICY IF EXISTS "Enable read access for all users" ON public.profiles;

CREATE POLICY "profiles_select_own"
  ON public.profiles FOR SELECT TO authenticated
  USING ((SELECT auth.uid()) = id);

CREATE POLICY "profiles_update_own"
  ON public.profiles FOR UPDATE TO authenticated
  USING ((SELECT auth.uid()) = id)
  WITH CHECK ((SELECT auth.uid()) = id);

-- Prevent views from bypassing caller RLS (PostgreSQL 15+)
ALTER VIEW public.user_dashboard_summary SET (security_invoker = on);

-- Lock down admin RPCs from anon/authenticated callers
REVOKE EXECUTE ON FUNCTION public.grant_pro_credits(uuid, integer) FROM PUBLIC, anon, authenticated;
GRANT EXECUTE ON FUNCTION public.grant_pro_credits(uuid, integer) TO service_role;

-- Harden SECURITY DEFINER functions with immutable search_path
ALTER FUNCTION public.handle_new_user() SET search_path = public, pg_temp;

-- Lock Supabase Storage buckets so users can only access their own <uid>/ folder
CREATE POLICY "avatars_owner_write"
  ON storage.objects FOR INSERT TO authenticated
  WITH CHECK (
    bucket_id = 'user-uploads'
    AND (storage.foldername(name))[1] = (SELECT auth.uid())::text
  );
```

> **Watch out for `profiles` role escalation:** If `profiles` contains a `plan`, `role`, or `credits` column and your `UPDATE` policy allows `authenticated` users to update their own row, a malicious user can call `supabase.from('profiles').update({ plan: 'enterprise', credits: 99999 })` directly from DevTools. Move billing/role columns into a separate `user_entitlements` table with **no** `UPDATE` policy for `authenticated`, or revoke column-level `UPDATE` privileges (`REVOKE UPDATE (plan, role, credits) ON public.profiles FROM authenticated;`).

### 1.3 External Read-Only `curl` PostgREST Exposure Check

Test your own live Supabase project from the terminal using your browser's `anon` key to verify unauthenticated callers cannot dump rows or enumerate sensitive tables:

```bash
SUPABASE_URL="https://<project-ref>.supabase.co"
ANON_KEY="<your-public-anon-key>"

# 1) Check which tables/RPCs PostgREST advertises in its OpenAPI spec
curl -s "${SUPABASE_URL}/rest/v1/" \
  -H "apikey: ${ANON_KEY}" \
  -H "Authorization: Bearer ${ANON_KEY}" \
  | jq -r '.paths | keys[]'

# 2) Read-only HEAD count probe on sensitive tables (expect 0 rows or 401/403)
for tbl in profiles users orders subscriptions invoices api_keys; do
  echo -n "Table ${tbl}: "
  curl -sI "${SUPABASE_URL}/rest/v1/${tbl}?select=*" \
    -H "apikey: ${ANON_KEY}" \
    -H "Authorization: Bearer ${ANON_KEY}" \
    -H "Prefer: count=exact" \
    | grep -iE '^(http/|content-range:)' | tr '\r\n' ' '
  echo ""
done
```

If `content-range: 0-0/412` (or `*/412`) appears on a private table, **unauthenticated visitors can read those 412 rows right now**.

> **Zero-signup browser check:** Run the free read-only [ShipBastion Supabase RLS Checker](https://shipbastion.com/tools/supabase-rls-checker) on your live URL to probe PostgREST table exposure automatically in seconds.

---

## 2. Lovable (`VITE_*`) and Cursor (`NEXT_PUBLIC_*`) Bundle Secrets, Source Maps & Edge Functions

In Vite (Lovable, Bolt) and Next.js (Cursor, v0), **every variable prefixed with `VITE_` or `NEXT_PUBLIC_` is statically inlined into browser JavaScript**. Removing `.env` from git does **not** protect a secret if it has a public prefix.

| Environment Variable | Safe in `VITE_` / `NEXT_PUBLIC_`? | Where It Belongs |
| :--- | :---: | :--- |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_PUBLISHABLE_KEY` | **Yes** (only with RLS enabled) | Browser + Server |
| `STRIPE_PUBLISHABLE_KEY` (`pk_live_*`) | **Yes** | Browser |
| `SUPABASE_SERVICE_ROLE_KEY` / `sb_secret_*` | **NEVER** (bypasses all RLS) | Server Route Handler / Edge Function only |
| `STRIPE_SECRET_KEY` (`sk_live_*`), `STRIPE_WEBHOOK_SECRET` (`whsec_*`) | **NEVER** | Server Route Handler / Edge Function only |
| `OPENAI_API_KEY` (`sk-proj-*`), `ANTHROPIC_API_KEY` (`sk-ant-*`) | **NEVER** | Server Route Handler / Edge Function only |
| `RESEND_API_KEY` (`re_*`), `POSTMARK_SERVER_TOKEN`, `AWS_SECRET_ACCESS_KEY` | **NEVER** | Server Route Handler / Edge Function only |

### 2.1 Terminal `curl` Check: Production JS Bundles, Exposed `.js.map` Source Maps & Leaked `service_role` JWTs

Run this read-only audit against your own deployed domain:

```bash
DOMAIN="https://yourapp.com"

# Fetch HTML and extract all first-party JS bundle URLs
JS_URLS=$(curl -sL "$DOMAIN" \
  | grep -oE '(src|href)="[^"]+\.js(\?[^"]*)?"' \
  | sed -E 's/^(src|href)="([^"]+)"/\2/' \
  | sort -u)

for path in $JS_URLS; do
  [[ "$path" == http* ]] && url="$path" || url="${DOMAIN}/${path#/}"
  body=$(curl -sL "$url")

  # 1) Check for exposed .js.map source map (expect 404, NOT 200)
  map_status=$(curl -s -o /dev/null -w "%{http_code}" "${url}.map")
  if [[ "$map_status" == "200" ]]; then
    echo "WARN: Public source map exposed (HTTP 200): ${url}.map"
  fi

  # 2) Scan bundle for live secret key patterns and Supabase service_role JWT payloads
  # (Base64 fragment "c2VydmljZV9yb2xl" decodes to "service_role")
  hits=$(printf "%s" "$body" | grep -oE '(sk_live_[0-9a-zA-Z]{20,}|rk_live_[0-9a-zA-Z]{20,}|sk-proj-[A-Za-z0-9_-]{32,}|sk-ant-[A-Za-z0-9_-]{32,}|sb_secret_[A-Za-z0-9_-]{20,}|re_[A-Za-z0-9_]{24,}|AKIA[0-9A-Z]{16}|gh[pousr]_[A-Za-z0-9]{36}|eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]*c2VydmljZV9yb2xl[A-Za-z0-9_-]*\.[A-Za-z0-9_-]+)' | head -n 5)
  if [[ -n "$hits" ]]; then
    echo "CRITICAL: Potential secret in ${url}:"
    echo "$hits" | sed 's/./*/g; s/^/  [REDACTED MATCH] /'
  fi
done
echo "Bundle & source map audit complete."
```

> **Zero-signup browser check:** Inspect every live production JavaScript bundle for exposed `.js.map` files and leaked client secrets with the free [ShipBastion SourceMap Checker](https://shipbastion.com/tools/sourcemap-checker).

### 2.2 Disable Public Source Maps in Production

```ts
// vite.config.ts (Lovable / Vite)
import { defineConfig } from 'vite';

export default defineConfig({
  build: {
    // Use 'hidden' if uploading maps to Sentry privately, or false to emit none
    sourcemap: false,
  },
});
```

```ts
// next.config.ts (Cursor / Next.js)
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  poweredByHeader: false,
  productionBrowserSourceMaps: false,
};

export default nextConfig;
```

### 2.3 Supabase Edge Functions & Webhook Verification

- Keep `verify_jwt = true` in `supabase/config.toml` for every authenticated Edge Function.
- Only set `verify_jwt = false` on public webhook endpoints (such as Stripe or Creem webhooks), and **always** verify the cryptographic webhook signature before touching your database:

```toml
# supabase/config.toml
[functions.create-checkout]
verify_jwt = true

[functions.stripe-webhook]
verify_jwt = false # Public endpoint — MUST verify Stripe-Signature header inside handler!
```

---

## 3. Production Security Headers, Supabase-Safe CSP, CORS & Dotfiles

Default hosting presets leave most security headers off so third-party widgets don't break. Below is a **Supabase + Stripe compatible** baseline `vercel.json` that passes Mozilla Observatory checks without breaking Supabase Auth, Realtime WebSockets, or Stripe Checkout.

### 3.1 Copy-Paste `vercel.json` (Supabase + Stripe Safe)

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "Strict-Transport-Security", "value": "max-age=63072000; includeSubDomains; preload" },
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" },
        { "key": "Permissions-Policy", "value": "camera=(), microphone=(), geolocation=(), payment=(self)" },
        { "key": "Cross-Origin-Opener-Policy", "value": "same-origin-allow-popups" },
        {
          "key": "Content-Security-Policy",
          "value": "default-src 'self'; base-uri 'self'; object-src 'none'; frame-ancestors 'none'; img-src 'self' data: blob: https://*.supabase.co; script-src 'self' https://js.stripe.com; style-src 'self' 'unsafe-inline'; connect-src 'self' https://*.supabase.co wss://*.supabase.co https://api.stripe.com; frame-src https://js.stripe.com https://hooks.stripe.com; upgrade-insecure-requests"
        }
      ]
    }
  ]
}
```

> **Note for Next.js App Router:** If you need nonce-based `script-src` without `'unsafe-inline'`, generate a per-request cryptographic nonce in `middleware.ts` and ensure you are running **Next.js `>=14.2.25` / `>=15.2.3`** (patched against middleware auth bypass `CVE-2025-29927`), while still checking session ownership inside every Server Action and Route Handler.

### 3.2 10-Second `curl` Header, CORS & Exposed Path Audit

```bash
DOMAIN="https://yourapp.com"

echo "=== 1. Baseline Security Headers ==="
curl -sI "$DOMAIN" | grep -iE '^(http/|strict-transport-security|content-security-policy|x-frame-options|x-content-type-options|referrer-policy|permissions-policy|cross-origin-opener-policy|x-powered-by):'

echo "=== 2. CORS Reflection Check (should NOT reflect evil.example with credentials) ==="
curl -sI -H "Origin: https://evil.example" "${DOMAIN}/api/health" \
  | grep -iE '^access-control-allow-(origin|credentials):'

echo "=== 3. Sensitive Dotfiles & Debug Endpoints (expect 404/403) ==="
for p in /.env /.env.local /.git/config /.git/HEAD /backup.sql /phpinfo.php /api/debug; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "${DOMAIN}${p}")
  echo "  ${p} -> HTTP ${code}"
done
```

---

## 4. Supabase Auth Custom SMTP & Email DNS (`SPF` / `DKIM` / `DMARC`)

Supabase's built-in mailer is strictly rate-limited (designed for local testing, not production signups). Before launch:

1. Connect **Custom SMTP** in **Supabase Dashboard → Project Settings → Authentication → SMTP Settings** (e.g., Resend, Postmark, or Amazon SES) using a dedicated sending subdomain like `auth.yourapp.com` or your verified apex domain.
2. Verify **SPF (<= 10 DNS lookups, RFC 7208)**, **DKIM**, and **DMARC (`p=quarantine` or `p=reject`)** — required by Gmail, Yahoo, and Microsoft Outlook in 2026 to keep magic links and password resets out of spam.

### 4.1 Real `dig` Email DNS Verification Commands

```bash
DOMAIN="yourapp.com"

echo "=== MX Records ==="
dig +short MX "$DOMAIN"

echo "=== SPF TXT Record (must be single v=spf1 record, <=10 DNS lookups) ==="
dig +short TXT "$DOMAIN" | grep -i "v=spf1"

echo "=== DMARC Policy (target p=quarantine or p=reject, avoid p=none long-term) ==="
dig +short TXT "_dmarc.${DOMAIN}"

echo "=== Common DKIM Selectors (Resend, Google Workspace, Postmark, M365) ==="
for sel in resend google selector1 selector2 pm k1 s1 default; do
  rec=$(dig +short TXT "${sel}._domainkey.${DOMAIN}")
  [[ -n "$rec" ]] && echo "  [FOUND] ${sel}._domainkey.${DOMAIN} -> ${rec:0:80}..."
done

echo "=== CAA Records (restrict which CAs can issue TLS certificates) ==="
dig +short CAA "$DOMAIN"
```

For a zero-downtime 4-stage rollout from `p=none` to `p=reject` across Resend, Postmark, and Google Workspace, see our companion guide: [Moving SaaS Email from DMARC `p=none` to `p=reject`](https://zcoldwater.github.io/launch-audit-reports/dmarc-spf-dkim-saas-guide-2026/).

---

## 5. AI Search Visibility (`/llms.txt` & `robots.txt`) Without SPA Soft-404s

Lovable and Vite apps deployed on Vercel, Netlify, or Cloudflare Pages typically use a catch-all rewrite (`/* -> /index.html`). If you forget to create `public/llms.txt` — or your rewrite rule catches `/llms.txt` before static files — your server returns **HTTP 200 with `text/html` (`<!doctype html>`)**, causing an **SPA soft-404** that breaks ChatGPT Search (`OAI-SearchBot`), Perplexity (`PerplexityBot`), and Claude (`ClaudeBot`).

### 5.1 Real `curl` `/llms.txt` & `robots.txt` Verification

```bash
DOMAIN="https://yourapp.com"

echo "=== Verify /llms.txt returns HTTP 200 AND text/plain (NOT text/html!) ==="
curl -sD - "$DOMAIN/llms.txt" | head -n 20

echo "=== Verify robots.txt allows AI search crawlers ==="
curl -s "$DOMAIN/robots.txt" | grep -iE 'User-agent|Disallow|Allow|OAI-SearchBot|PerplexityBot|ClaudeBot|GPTBot'
```

### 5.2 Fix SPA Catch-All Rewrites in `vercel.json`

Place static files in `public/llms.txt` and `public/robots.txt`, and exclude `.txt` / `.xml` / `.json` files from the SPA fallback:

```json
{
  "rewrites": [
    {
      "source": "/((?!api/|llms\\.txt|robots\\.txt|sitemap\\.xml|\\.well-known/).*)",
      "destination": "/index.html"
    }
  ]
}
```

---

## 6. Drop-In `.cursor/rules/supabase-security.mdc` Guardrail

Save this file in `.cursor/rules/supabase-security.mdc` so Cursor never re-introduces insecure patterns during future feature sprints:

```markdown
---
description: Production security guardrails for Cursor, Lovable, Next.js, Vite, and Supabase
globs: ["**/*.ts", "**/*.tsx", "**/*.sql", "**/next.config.*", "**/vite.config.*", "**/vercel.json"]
alwaysApply: true
---

1. NEVER prefix secret keys (`SUPABASE_SERVICE_ROLE_KEY`, `STRIPE_SECRET_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `RESEND_API_KEY`) with `NEXT_PUBLIC_` or `VITE_`.
2. Every new PostgreSQL table in `public` MUST include `ALTER TABLE ... ENABLE ROW LEVEL SECURITY;` plus explicit per-operation (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) policies scoped to `(SELECT auth.uid())`. NEVER write `USING (true)` or `WITH CHECK (true)` on user-owned tables.
3. Every new PostgreSQL view in `public` MUST set `WITH (security_invoker = on)`.
4. Every `SECURITY DEFINER` function MUST set `SET search_path = public, pg_temp` and explicitly revoke `EXECUTE` from `anon` unless intentionally public.
5. Never rely solely on `middleware.ts` for authorization; verify `auth.getUser()` (not `getSession()`) inside every Server Action, Route Handler, and Edge Function.
6. Keep `productionBrowserSourceMaps: false` (Next.js) and `build.sourcemap: false` (Vite) in production builds.
```

---

## 7. Automate Every PR in 5 Lines (GitHub Actions + Cursor MCP)

Manual checklists rot after your first hotfix. Automate all 3 launch pillars — **Web Security (JS secrets, SourceMaps, Supabase RLS, CSP/HSTS)**, **Email DNS (`SPF`/`DKIM`/`DMARC`)**, and **AI Search (`/llms.txt` & crawlers)** — automatically on every pull request and inside your IDE:

### GitHub Actions CI/CD Gate ([`zColdWater/shipbastion-action`](https://github.com/zColdWater/shipbastion-action))

```yaml
- name: ShipBastion Launch Audit
  uses: zColdWater/shipbastion-action@v1
  with:
    url: https://yourapp.com
    fail-below-grade: C
```

### Cursor / Claude Code / Windsurf Remote MCP ([`zColdWater/shipbastion-mcp`](https://github.com/zColdWater/shipbastion-mcp))

Connect the zero-install remote Streamable HTTP MCP server directly in Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "shipbastion": {
      "url": "https://api.shipbastion.com/mcp"
    }
  }
}
```

Or run a free, zero-signup live scan on any public URL right now with **[ShipBastion](https://shipbastion.com)**, our standalone **[Supabase RLS Checker](https://shipbastion.com/tools/supabase-rls-checker)** and **[SourceMap Checker](https://shipbastion.com/tools/sourcemap-checker)**, explore the interactive **[100 Indie Apps Launch Benchmark](https://shipbastion.com/benchmarks/100-indie-apps)**, or watch the **[4-Minute Bright YouTube Walkthrough](https://www.youtube.com/watch?v=_JVPpd24szI)**.

---

### Related 2026 Engineering Guides & Live Tools

- [Free Supabase RLS Exposure Checker](https://shipbastion.com/tools/supabase-rls-checker) · [Free Production SourceMap Checker](https://shipbastion.com/tools/sourcemap-checker)
- [Interactive 100 Indie Apps Launch Readiness Benchmark (2026)](https://shipbastion.com/benchmarks/100-indie-apps) ([raw GitHub Pages dataset](https://zcoldwater.github.io/launch-audit-reports/indie-launch-benchmark-2026/))
- [4-Min YouTube Walkthrough: Cursor & Lovable Apps Leak API Keys — 4 Pre-Launch Fixes](https://www.youtube.com/watch?v=_JVPpd24szI)
- [The 2026 Vibe-Coding Security Checklist (HTML Edition)](https://zcoldwater.github.io/launch-audit-reports/vibe-coding-security-checklist-2026/)
- [How to Configure `/llms.txt`, `OAI-SearchBot`, and `PerplexityBot` in 2026](https://zcoldwater.github.io/launch-audit-reports/llms-txt-and-ai-crawler-guide-2026/)
- [Moving SaaS Email from DMARC `p=none` to `p=reject` Without Breaking Resend or Postmark](https://zcoldwater.github.io/launch-audit-reports/dmarc-spf-dkim-saas-guide-2026/)
