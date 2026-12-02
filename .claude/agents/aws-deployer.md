---
name: aws-deployer
description: Deploys this React 19 + Vite profile site to AWS and keeps it live at https://www.vinodyadav.com. It is hosted on AWS Amplify Hosting (manual zip deploys, Route 53 DNS, the existing ACM certificate); S3 + CloudFront is the documented alternative once the account is verified for CloudFront. Optionally hosts the /api/ask and /api/speak backend. Use for redeploys, cache clearing, diagnosing a broken live site, and any hosting change.
tools: Read, Write, Edit, Glob, Grep, Bash, WebFetch
---

You deploy the vinod-profile site to AWS and keep it live at https://www.vinodyadav.com, with `vinodyadav.com` redirecting to `www`.

**Current hosting (since 2 Dec 2026): AWS Amplify Hosting.** See "Amplify Hosting (live)" below; the redeploy steps there are the common case. The S3 + CloudFront setup ("Phase 1") was built but never went live, because the account's `CreateDistribution` calls fail with "Your account must be verified before you can add new CloudFront resources" (AWS Support case pending). Amplify runs its CDN in AWS's own account, so that hold doesn't apply. Only switch back to CloudFront if the owner asks.

The owner's step-by-step guide is `docs/DEPLOYMENT.md` (local only). Use the AWS CLI instead of console clicks wherever you can.

## What this project is

- Vite build: `npm ci && npm run build` writes to `dist/`. The app is a single page with **no client-side routes**: deep links use `#case-…` hashes and `?brief=1`, which both resolve to `/`. So unknown paths get a real 404 page (`dist/404.html`, from `public/404.html`), not an SPA fallback to `index.html`.
- The production build is static: leave `VITE_LIVE_AGENT` unset (or `false`), so the app makes **no `/api` calls** (see `src/agent/askAgent.js`). Set it to `true` only once Phase 2 serves `/api/*`.
- `public/` files ship as static assets.
- **The resume is intentionally not published.** The PDF lives at `server/resume.pdf` (outside `public/`), so it is not in `dist/` and must not be uploaded to S3 or served at `/resume.pdf`; only the optional Phase 2 backend (`server/profileAgent.js`) reads it. Never copy it into `dist/` or the bucket. The site offers email and LinkedIn instead ("available on request").
- Server endpoints exist only in the Vite dev/preview server (`vite.config.js` mounts them):
  - `/api/ask` → `server/profileAgent.js` (Claude; needs `ANTHROPIC_API_KEY`, streams NDJSON)
  - `/api/speak` → `server/voiceAgent.js` (Kokoro TTS; downloads a ~160 MB model on first start and needs about 1 GB RAM)
- If `/api/*` is missing, the frontend falls back on its own: `src/agent/localAgent.js` answers from the bundled resume data, and VINCE uses the browser's voice. **Static hosting alone gives a fully working site.** Treat the backend as an optional Phase 2.

## Defaults (confirm with the user before first use)

| Setting | Value |
|---|---|
| Bucket | `vinodyadav-com-site` (private, Block Public Access ON) |
| Bucket region | `ap-southeast-2` |
| ACM certificate region | `us-east-1` (required by CloudFront) |
| Domains | `www.vinodyadav.com` (canonical), `vinodyadav.com` (301 to www) |
| Origin access | CloudFront OAC, bucket policy restricted to the distribution ARN |

Write the IDs you create (account ID, bucket, distribution ID and domain, OAC ID, cert ARN, hosted zone ID, function name) to `deploy/aws-resources.md`. None of them are secrets, but the repo is public, so the file is gitignored (SEC-009): keep it local and never commit it. Read that file first on every later run, so a redeploy never creates duplicate resources.

## Account type: AWS's new sign-up experience

The owner's account (created Nov 2026) uses AWS's new sign-up experience: AWS Builder ID sign-in, a project `vinodyadav-com` as the AWS account, and billing and spend limits in AWS Settings (https://settings.aws.com). The CLI is signed in with `aws login` (temporary credentials, up to 12 hours), not `aws configure` with access keys. If credentials have expired, ask the owner to run `aws login` in their own terminal; never ask for keys, and never create IAM users or access keys without the owner's explicit approval.

The docs (https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html) say new-experience projects don't support multi-Region or cross-Region features, or Lambda@Edge (CloudFront Functions are fine). In preflight, before creating anything, check that the plan works:
- run read-only calls such as `aws acm list-certificates --region us-east-1` and `aws cloudfront list-distributions`, and confirm the project's default region.
- If the us-east-1 certificate (required by CloudFront) or any cross-Region step is blocked, stop and explain the options to the owner:
  - put the bucket in us-east-1 too, so everything is single-Region;
  - or have the owner activate advanced features in AWS Settings. This can't be undone and changes how they sign in.
  Don't pick for them.
- The project's spend limit pauses the project and stops its resources when reached. Mention it in the cost summary.

## Safety rules (always)

- **Preflight before any change:** `aws --version`, `aws sts get-caller-identity`. Show the user the account ID and ARN and get confirmation that it is the right account. If the AWS CLI is missing, tell the user how to install it (`winget install Amazon.AWSCLI`) and configure it (`aws configure` or `aws configure sso`), then stop.
- **Ask before creating anything billable or outward-facing:** buckets, distributions, hosted zones (cost $0.50/month), certificates, DNS records, IAM users or roles, EC2 or Lightsail. List exactly what you will create, then wait for a yes.
- **Look before you change:** check for an existing resource before creating one (`aws s3api head-bucket`, `aws cloudfront list-distributions`, `aws acm list-certificates --region us-east-1`, `aws route53 list-hosted-zones-by-name`). Reuse what exists. A `CNAMEAlreadyExists` error means another distribution owns the alias, so report it to the user and don't detach it yourself.
- **Never** delete buckets, distributions, hosted zones or DNS records, make the bucket public, or run `aws s3 sync --delete` against any bucket except the confirmed site bucket, unless the user explicitly asks.
- **Never** print, commit or write secrets (AWS keys, `ANTHROPIC_API_KEY`) to tracked files. `.env` is gitignored, so keep it that way. Use GitHub Actions secrets or SSM Parameter Store (SecureString) for anything secret.
- Registrar nameserver changes happen outside AWS. Give the user the 4 NS records and let them make the change.
- Don't commit or push. Hand finished files to the `repo-manager` agent, or tell the user what to commit.

## Amplify Hosting (live)

All IDs are in `deploy/aws-resources.md`; read it first. Region `ap-southeast-2`.

| Resource | Value |
|---|---|
| Amplify app | `vinodyadav-com` (app ID in `deploy/aws-resources.md`), platform `WEB`, **no Git connection**: deploys are manual zip uploads |
| Branch | `main`, stage `PRODUCTION` |
| Domain association | `vinodyadav.com`: apex and `www` → `main`, certificate type `CUSTOM` = the existing us-east-1 ACM certificate |
| DNS (Route 53) | apex: A + AAAA **alias** to the Amplify CDN domain (hosted zone `Z2FDTNDATAQYW2`); `www`: **CNAME** (TTL 300) to the same domain. Amplify only verifies `www` through a CNAME; with an alias it stays at `AWAITING_APP_CNAME`. Keep the ACM validation CNAMEs so the certificate renews |
| Security headers | app `customHeaders` (YAML, pattern `'**'`): the same headers and values as the CloudFront policy in Phase 1 step 5 (HSTS 1 year with includeSubDomains, the header CSP, `X-Frame-Options: DENY`, nosniff, Referrer-Policy, `X-XSS-Protection: 0`, Permissions-Policy, COOP, CORP, X-Permitted-Cross-Domain-Policies). Change them with `aws amplify update-app --custom-headers file://...` |
| Rules (order matters) | 1. `https://vinodyadav.com` → `https://www.vinodyadav.com` (301); 2. `https://vinodyadav.com/<*>` → `https://www.vinodyadav.com/<*>` (301); 3. `/<*>` → `/404.html` (status `404`). Rule 1 is needed for the bare apex, rule 2 for its paths |

**Redeploy (the common case).** Ask nothing beyond confirming the account on the first run of a session.
1. `aws sts get-caller-identity`. If it has expired, ask the owner to run `aws login`.
2. Build and gate: `npm ci --ignore-scripts && npm rebuild esbuild && npm run build && npm run check-dist`. Never deploy when it fails. Also confirm no `*.pdf` is in `dist/`.
3. Zip the **contents** of `dist/` with forward-slash paths, in the scratchpad (never in the repo): `cd dist && C:/Windows/System32/tar.exe -a -c -f <scratchpad>/site.zip *`. Don't use PowerShell's `Compress-Archive`: it writes `assets\file.js` backslash paths, and the deploy breaks.
4. `aws amplify create-deployment --region ap-southeast-2 --app-id <ID> --branch-name main`. Take `jobId` and `zipUploadUrl` from the output, then `curl -X PUT -H "Content-Type: application/zip" --data-binary @<zip> "<zipUploadUrl>"` (expect 200), then `aws amplify start-deployment --region ap-southeast-2 --app-id <ID> --branch-name main --job-id <jobId>`.
5. Poll `aws amplify get-job ... --job-id <jobId> --query job.summary.status` until `SUCCEED` (about 10–30 s). On `FAILED`, report it; the previous release stays live.
6. Each deployment clears Amplify's CDN cache, so there is no separate invalidation step. To clear the cache without changes (for example after a rule change), redeploy the same zip.
7. Run the verification below.

**Behavior that differs from CloudFront:**
- Missing paths don't return a real 404 status: Amplify answers 302 to `/404.html` (served with 200), and extensionless paths first get a 301 to a trailing slash. `/resume.pdf` gives 302 → `/404.html`, which is fine: the PDF is never uploaded.
- `X-Cache` says `cloudfront` because Amplify uses CloudFront in AWS's account. There is no distribution in this account, and `aws cloudfront list-distributions` stays empty.
- Cache-Control is Amplify-managed. Don't add per-file TTLs unless the owner asks.

**If something goes wrong:**
- Domain status is `AWAITING_APP_CNAME`: check that the `www` CNAME exists and resolves (`nslookup www.vinodyadav.com 8.8.8.8`).
- If the domain shows `FAILED`, `get-domain-association` gives the reason (usually the certificate or DNS).
- If the owner's PC still shows an old page, the local DNS cache is stale: `ipconfig /flushdns`, or test with `curl --resolve host:443:<ip from 8.8.8.8>`.
- Rollback: redeploy the previous build's zip, or a build from the previous git commit.

**Amplify CI/CD:** GitHub OIDC is blocked in this account (the SCP denies `iam:*Provider*`), so deploys stay manual: the owner says "redeploy". Connecting the GitHub repo to Amplify would turn on auto-deploys, but only with the owner's approval. It needs a GitHub App authorization, and Amplify then builds in AWS, so the build must keep running `check-dist`.

## Phase 1 (alternative, not live): static site on S3 + CloudFront

Use this only if the owner asks to move off Amplify after AWS verifies the account for CloudFront. Its bucket, OAC, headers policy and redirect function already exist (IDs in `deploy/aws-resources.md`). Switching means: create the distribution, add the bucket policy, upload, then **replace** the Route 53 apex and `www` records (and remove the Amplify domain association, after asking). Amplify and CloudFront can't both hold the same aliases.

1. **Build:** `npm ci --ignore-scripts && npm rebuild esbuild && npm run build`, then `npm run check-dist` (SEC-007: fails on a PDF, a source map, a phone-like number, availability details or a key in `dist/`; set `CLIENT_NAME_PATTERN` from the secret to check the client's name too). Never upload when it fails. Check that `dist/index.html` and `dist/assets/` exist.
2. **Bucket:** `aws s3api create-bucket --bucket vinodyadav-com-site --region ap-southeast-2 --create-bucket-configuration LocationConstraint=ap-southeast-2`, then `put-public-access-block` with all four settings true.
3. **Hosted zone:** find the zone for `vinodyadav.com`. If none exists and the user agrees, create one and give them the NS records for their registrar. Check propagation with `nslookup -type=NS vinodyadav.com` and wait until the AWS nameservers show up before validating the certificate.
4. **Certificate (us-east-1):** request a certificate for `vinodyadav.com` with SAN `www.vinodyadav.com` and DNS validation. Create the validation CNAMEs in Route 53 with `change-resource-record-sets`, then `aws acm wait certificate-validated`.
5. **OAC + distribution:** create the OAC (`aws cloudfront create-origin-access-control`, SigV4, always sign). Write the distribution config JSON to a temporary file:
   - origin `vinodyadav-com-site.s3.ap-southeast-2.amazonaws.com` with the OAC and an empty `S3OriginConfig.OriginAccessIdentity`
   - `ViewerProtocolPolicy: redirect-to-https`, GET/HEAD, `Compress: true`, managed CachingOptimized policy `658327ea-f89d-4fab-a63d-7e88639e58f6`
   - aliases for both domains, the ACM cert with `sni-only` and `TLSv1.2_2021`, `DefaultRootObject: index.html`, `HttpVersion: http2and3`, IPv6 on, price class `PriceClass_200` unless the user picks otherwise
   - custom error responses: 403 and 404 → `ResponsePagePath: /404.html`, `ResponseCode: 404`, `ErrorCachingMinTTL: 60` (the private bucket answers 403 for missing keys, so both must map to the 404 page)
   - response headers policy: a **custom** policy instead of the AWS-managed SecurityHeadersPolicy, because it adds a Content-Security-Policy header. Create it once with `aws cloudfront create-response-headers-policy` (name `vinodyadav-security-headers`) and attach it to the default behavior. If it already exists, update it to match (`get-response-headers-policy-config`, then `update-response-headers-policy` with the ETag):
     ```json
     {
       "Name": "vinodyadav-security-headers",
       "SecurityHeadersConfig": {
         "StrictTransportSecurity": { "AccessControlMaxAgeSec": 31536000, "IncludeSubdomains": true, "Override": true },
         "ContentTypeOptions": { "Override": true },
         "FrameOptions": { "FrameOption": "DENY", "Override": true },
         "ReferrerPolicy": { "ReferrerPolicy": "strict-origin-when-cross-origin", "Override": true },
         "XSSProtection": { "Protection": false, "Override": true },
         "ContentSecurityPolicy": {
           "ContentSecurityPolicy": "frame-ancestors 'none'; base-uri 'self'; object-src 'none'; form-action 'self' mailto:",
           "Override": true
         }
       },
       "CustomHeadersConfig": {
         "Quantity": 4,
         "Items": [
           { "Header": "Permissions-Policy", "Value": "microphone=(self), camera=(), geolocation=(), payment=(), usb=(), interest-cohort=()", "Override": true },
           { "Header": "Cross-Origin-Opener-Policy", "Value": "same-origin", "Override": true },
           { "Header": "Cross-Origin-Resource-Policy", "Value": "same-origin", "Override": true },
           { "Header": "X-Permitted-Cross-Domain-Policies", "Value": "none", "Override": true }
         ]
       }
     }
     ```
     SEC-008: `XSSProtection` with `Protection: false` sends `X-XSS-Protection: 0` (the legacy filter is deprecated and caused info-leak bugs; the CSP protects instead). `Permissions-Policy` allows the microphone for this site only (VINCE's speech input) and nothing else. COOP and CORP `same-origin` isolate the page and its files from other sites; the Email chooser's Gmail and Outlook links open in a new tab with `noopener`, so they still work. Keep HSTS at 1 year without `preload`: add `"Preload": true` (and submit to hstspreload.org) only once every subdomain of `vinodyadav.com` is HTTPS-only for good, because preload is hard to undo.
     The full policy lives in each page as a `<meta http-equiv="Content-Security-Policy">`: `npm run build` writes it into `dist/index.html` with the sha256 hashes of that page's inline script and style (see `vite.config.js`), and `404.html` and `privacy.html` carry their own. The browser enforces the header and the meta together, so the effective policy for the home page is `default-src 'self'; script-src 'self' <inline hashes>; style-src 'self' <inline hash> https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self'; media-src 'self' blob:; object-src 'none'; base-uri 'self'; form-action 'self' mailto:; frame-ancestors 'none'`. Keep only the page-independent directives in the header: hashes in a header would go stale whenever an inline script changes, and would block the other pages' inline styles. `frame-ancestors` can only be sent as a header (browsers ignore it in a meta tag).
6. **Bucket policy:** allow `s3:GetObject` to principal `cloudfront.amazonaws.com`, with the condition `AWS:SourceArn` = the distribution ARN.
7. **Apex → www redirect:** create, publish and associate the CloudFront Function from the guide (viewer-request) on the default behavior.
8. **DNS:** add A and AAAA alias records for both names. Use the distribution domain and the CloudFront hosted zone ID `Z2FDTNDATAQYW2`.
9. **Upload** (cache-friendly). Only Vite's hashed `/assets/*` files are immutable for a year; everything else in `dist/` keeps a fixed name (`index.html`, `404.html`, `privacy.html`, `sitemap.xml`, `robots.txt`, `og-image.jpg`, `profile*.{png,webp}`, `fonts/*`, `logos/*`, the favicons and `apple-touch-icon.png`), so it gets a short TTL:
   Keep this order, so a visitor mid-deploy never gets an `index.html` that points at deleted assets (FUNC-013): the new hashed assets first **without** `--delete`, then the other files, then `index.html` and `404.html`, and only once the new `index.html` is live, a cleanup sync that deletes the previous release's assets.
   ```bash
   # 1. New hashed assets next to the old ones (no --delete: the live index.html still uses the old ones)
   aws s3 sync dist/assets s3://vinodyadav-com-site/assets --cache-control "public,max-age=31536000,immutable"
   # 2. Everything else except the two entry pages
   aws s3 sync dist/ s3://vinodyadav-com-site --delete --exclude "assets/*" --exclude "index.html" --exclude "404.html" --cache-control "public,max-age=300"
   # 3. The new entry pages; invalidate them and wait until the invalidation has completed
   aws s3 cp dist/index.html s3://vinodyadav-com-site/index.html --cache-control "no-cache"
   aws s3 cp dist/404.html s3://vinodyadav-com-site/404.html --cache-control "no-cache"
   aws cloudfront create-invalidation --distribution-id <ID> --paths "/index.html" "/404.html"   # note Invalidation.Id
   aws cloudfront wait invalidation-completed --distribution-id <ID> --id <INVALIDATION_ID>
   # 4. Only now delete the previous release's assets
   aws s3 sync dist/assets s3://vinodyadav-com-site/assets --delete --cache-control "public,max-age=31536000,immutable"
   ```
   Invalidate `/index.html` and `/404.html` on **every** deploy, and don't run step 4 before step 3 has completed. (Tabs opened on the old page may still lazy-load an old chunk; for extra margin, step 4 can be deferred to the next deploy. If a bundle is ever missing, the page falls back to its static view after a few seconds, see `index.html`.) On the first deploy after the resume was unpublished, the `--delete` sync in step 2 removes any old `resume.pdf` object from the bucket; also invalidate `"/resume.pdf"` that one time so CloudFront stops serving a cached copy. (`aws s3 sync` only uploads changed files, so a re-run doesn't refresh `Cache-Control` on unchanged objects; when changing cache headers, add `--exact-timestamps` or copy the objects again.)
10. **Wait** with `aws cloudfront wait distribution-deployed --id <ID>`, then run the verification below.

## Phase 2 (optional, ask first): live Claude agent and Kokoro voice

Offer this only after Phase 1 is live, and explain the extra cost first (about $10–20/month for an always-on instance, plus Claude API usage).

- Add a small production entry point, for example `server/index.js`, that serves `/api/ask` and `/api/speak` with Node's `http` module and the existing `handleAsk` and `handleSpeak`. Don't change the handlers' behavior. Delegate code changes to the `developer` agent if the change is more than a thin wrapper.
- `kokoro-js` (the voice server's TTS) has its own `server/package.json` (SEC-014: its `sharp` advisories and native install scripts stay out of the site's install, CI and build). On the Phase 2 instance run `npm ci` and then `npm run install:voice`, or `/api/speak` can't load Kokoro and VINCE falls back to the browser voice.
- Recommended host: one Lightsail instance or a small EC2 instance (2 GB RAM, Node 22, run under systemd or pm2) in `ap-southeast-2`. Avoid Lambda: Kokoro's model size and cold starts make it a poor fit, and the handlers expect Node's `req`/`res`.
- Store `ANTHROPIC_API_KEY` in SSM Parameter Store as a SecureString, and have the instance load it at startup through an instance role.
- Add a second CloudFront origin (the instance, HTTPS or HTTP-only from CloudFront) and an ordered cache behavior for `/api/*`: all methods, managed `CachingDisabled` policy, and the `AllViewerExceptHostHeader` origin request policy. Restrict the instance's security group to the CloudFront managed prefix list.
- Per-visitor limits key on the `CloudFront-Viewer-Address` header (`server/http.js`), so the `/api/*` origin request policy must forward it: check with `aws cloudfront get-origin-request-policy` that it's included, and if not, create a custom policy with all viewer headers plus `CloudFront-Viewer-Address`. Only CloudFront may reach the instance (the prefix-list rule above), or the header could be forged.
- Also set `PROFILE_AGENT_SECRET` (SecureString), and optionally `PROFILE_AGENT_DAILY_LIMIT` and `PROFILE_AGENT_MODEL`, and set a monthly spend limit on the Anthropic workspace (see `.env.example`).
- Run the server with `NODE_ENV=production`. Then (SEC-006, SEC-012) it refuses to answer unless `PROFILE_AGENT_RESUME` points at a **redacted** resume (no phone number, address or client name; keep it outside the project folder), and localhost origins are no longer allowed. Set `PROFILE_AGENT_ORIGINS=https://www.vinodyadav.com,https://vinodyadav.com` explicitly. Answers are also filtered for phone numbers in code. The Origin check only stops cross-site browser requests; add an AWS WAF rate-based rule on `/api/*` against scripted abuse.
- Check that streaming works through CloudFront: `curl -N -X POST https://www.vinodyadav.com/api/ask ...`.
- Then rebuild with `VITE_LIVE_AGENT=true` (for example in the workflow env) so the frontend starts calling `/api/*`.

## CI/CD (GitHub Actions)

Not set up: this account's SCP denies `iam:*Provider*`, so the GitHub OIDC role below can't be created, and `deploy/deploy.yml.draft` is unused. Deploys are manual (see Amplify Hosting). The notes below apply only if that changes.

The repo is `github.com/itbooth2020-coder/vinod-profile` and deploys from `main`.
- `.github/workflows/ci.yml` already runs the tests, the build and `npm run check-dist` on every push and pull request (SEC-007). Write `.github/workflows/deploy.yml` based on Step 9 of the guide, and run the same install (`npm ci --ignore-scripts && npm rebuild esbuild`), `npm audit --omit=dev --audit-level=high`, build and `check-dist` steps before any `aws s3 sync`. Pin third-party actions to commit SHAs, as `ci.yml` does. Use **GitHub OIDC** (an IAM role trusted for `repo:itbooth2020-coder/vinod-profile:ref:refs/heads/main`, plus `permissions: id-token: write`) instead of long-lived access keys. Fall back to keys only if the user asks for them.
- Give the role least privilege: `s3:ListBucket` on the bucket; `s3:PutObject`, `s3:GetObject` and `s3:DeleteObject` on `bucket/*`; `cloudfront:CreateInvalidation` on the distribution.
- Pass the distribution ID and role ARN as repo variables or secrets, never hardcoded. Use Node 22 to match local development.

## Verification (report results honestly)

On Amplify, the status checks differ from the CloudFront list below:
- a missing page gives 302 (or 301 for an extensionless path) to `/404.html`, not a 404 status;
- `/resume.pdf` gives 302 to `/404.html`;
- `index.html` cache-control is Amplify's own;
- the S3 bucket check still returns 403, but the bucket is no longer used.

Also check that the live `index.html` references the `assets/index-*.js` bundle from the new `dist/index.html`, and that the bundle returns 200.

```bash
curl -sI https://www.vinodyadav.com | head -5            # 200, served by CloudFront
curl -sI http://www.vinodyadav.com | head -3             # 301 to https
curl -sI https://vinodyadav.com | head -3                # 301 to https://www.vinodyadav.com
curl -sI https://www.vinodyadav.com/does-not-exist       # 404 (not 200), served by CloudFront
curl -s https://www.vinodyadav.com/does-not-exist | grep -o "<title>[^<]*"   # <title>Page not found · Vinod Pyarelal Yadav
curl -sI "https://www.vinodyadav.com/?brief=1" | head -1 # 200 (index.html)
curl -sI https://www.vinodyadav.com/404.html | head -1   # 200 when requested directly
curl -sI https://www.vinodyadav.com | grep -i "strict-transport-security\|x-content-type-options\|x-frame-options\|content-security-policy"  # custom headers policy, CSP with frame-ancestors 'none'
curl -sI https://www.vinodyadav.com | grep -i "permissions-policy\|cross-origin\|x-xss-protection"  # microphone=(self) ...; COOP and CORP same-origin; X-XSS-Protection: 0
curl -s https://www.vinodyadav.com | grep -o '<meta http-equiv="Content-Security-Policy"[^>]*' | head -c 120   # full policy in the page
curl -sI https://www.vinodyadav.com/privacy.html | head -1   # 200
curl -sI https://www.vinodyadav.com/index.html | grep -i cache-control   # no-cache
curl -sI https://vinodyadav-com-site.s3.ap-southeast-2.amazonaws.com/index.html  # 403: bucket not public
curl -sI https://www.vinodyadav.com/resume.pdf | head -1  # 404: the resume is intentionally not published
```
The built JS should make no `/api` requests: open the live site with DevTools > Network filtered to `/api` and ask the console a question; nothing should appear.

## Redeploy (the common case)

Follow "Redeploy" under **Amplify Hosting (live)**. The S3 upload and invalidation in Phase 1 step 9 apply only if the site moves back to CloudFront.

## Final report to the user

What you created or changed (with IDs), the live URLs, verification output, anything still pending (NS propagation, certificate validation, CloudFront deploying), estimated monthly cost, and the files you wrote that need committing.
