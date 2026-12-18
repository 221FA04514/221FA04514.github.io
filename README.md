# RT Media Studio — OAuth branding website draft

DO NOT PUBLISH UNTIL REVIEWED.

1. Public support email supplied by owner: ravisimpliefies@gmail.com. Confirm spelling before publication.
2. Review the wording against the actual local repository, particularly which YouTube analytics fields are forwarded to Gemini/Claude, retention/deletion procedures, local credential protections, external providers, and exact authorized scopes. State actual sharing and retention practices accurately; do not publish aspirational controls as if implemented. Implement required controls before publishing. Update privacy.html accordingly.
3. Keep only index.html, privacy.html, terms.html, style.css and a Google verification file (if needed) on the public website. Do not publish .env, tokens, job data, source automation, or logs.
4. Create a separate public GitHub repository, preferably 221FA04514.github.io if available, and upload the website files at its root. GitHub Settings > Pages > Deploy from a branch > main > /(root). Enable HTTPS. If the username root site already exists, do not overwrite it; use a separate repository and confirm Google accepts its domain.
5. Confirm all three pages are public and links work in a signed-out browser.
6. Google Search Console: add a URL-prefix property for the actual HTTPS site origin. Follow Google's ownership verification instructions. If using the HTML verification file, publish the exact file at the requested location and retain it. Confirm Google Auth Platform accepts the authorized domain. URL-prefix verification is not a guarantee of OAuth brand/domain acceptance.
7. Google Cloud > Google Auth Platform > Branding: app name RT Media Studio (or match existing OAuth app branding), approved support email, homepage and privacy/terms URLs on the same host, authorized domain, developer contact. Save.
8. Audience > Publish app / In production. If verification is required, follow the Verification Center instructions; a private owner-operated workflow may qualify for an exception depending on configuration/scopes.
9. Re-authorize the Ravi Simplifies OAuth client only and store fresh tokens locally using the existing authorization flow. Verify the authenticated channel matches UC5LG9u_lO1GzLSoTMsGW2hA. Test analytics and private upload. Never expose tokens or change Ask Bujjigadu's token.
10. Leave scheduling paused until the live test passes. Production status removes the standard Testing-mode 7-day refresh-token expiry, but tokens can still expire or be revoked for other reasons. Maintain reconnect handling.
