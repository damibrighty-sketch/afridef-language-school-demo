# Afridef Language School — production checklist

Current site: static informational website with WhatsApp enquiry links. It has no backend, database, user accounts, admin area, online payments, contact form, analytics or email-sending service.

## Seven-item audit (27 Dec 2026)

1. **EULA — not applicable now.** No app or downloadable software is supplied. the Terms section explains this and covers website use. Add a real EULA only if a student app/software product is launched.
2. **Terms of Service / Terms of Use — added.** See the `#terms` section, linked from every footer.
3. **Privacy Policy — added.** See the `#privacy` section, linked from every footer. Update it before adding forms, accounts, payments, analytics or email tools.
4. **2FA — production-only.** There is no login to protect today, so no fake 2FA was added. If an admin/student portal is built, authentication and 2FA must be enforced server-side (for example TOTP/passkeys), with rate limiting, secure session cookies, password hashing via the auth provider, audit logs and recovery controls.
5. **PostHog — not enabled.** No tracking script, project key or network call was added. Before enabling: get the school's approval, update the Privacy Policy, add consent where required, minimise events, disable sensitive autocapture/session replay unless justified, and keep keys/configuration in the deployment environment. A public PostHog project key is not a server secret, but it must still be the school's own key.
6. **Resend — not enabled.** There is no form/backend to send email, and no API key was added. If enquiry forms are added, send mail only from a server/serverless function, store `RESEND_API_KEY` as a server environment secret, verify the sending domain (SPF/DKIM/DMARC), validate/rate-limit form input, and never expose the key in browser JavaScript.
7. **Admin security — no admin exists.** No fake `/admin` page or client-side password was added. `_headers` adds Cloudflare Pages security headers; GitHub Pages does not support custom response headers, so the HTML also carries a restrictive CSP/referrer meta where supported. A future admin must be server-authenticated and authorised, hidden links alone are not security, and admin routes must return 401/403 to unauthorised users.

## Before production launch

- Confirm the public WhatsApp number (currently 0806 367 2881) and all course, fee, schedule and location details with Afridef.
- Use the school's own domain and hosting accounts; keep registrar/hosting MFA enabled.
- Decide the canonical domain, then update canonical/OG/schema/robots/sitemap together.
- Keep `google5314f9a56118f8ea.html` while Search Console verification depends on it.
- If analytics/forms/payments/accounts are added, update Terms/Privacy first and test consent, data retention and deletion requests.
- Never commit API keys, passwords, recovery codes or `.env` files.
