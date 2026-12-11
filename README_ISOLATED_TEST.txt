PRO DETAILERS V4.32 — ISOLATED TEST DEPLOYMENT PACKAGE

Target Worker: pro-detailers-v4-32-test
Target URL: https://pro-detailers-v4-32-test.shelkesachin27.workers.dev

SAFETY:
- This package is configured for the isolated test Worker only.
- It does not add or modify prodetailers.in or www.prodetailers.in domains.
- The test host is blocked from indexing (robots.txt and X-Robots-Tag).
- Production host redirects have been removed from this test copy only.
- Worker CORS allows only the isolated test host.
- Do not copy these settings into the production Worker.

DEPLOYMENT REQUIREMENTS:
- Use this package only with the new Worker named pro-detailers-v4-32-test.
- Wrangler config uses static assets from the package root and routes /api/* through worker.js.
- To test Google Reviews, configure the secret GOOGLE_PLACES_API_KEY on this test Worker only. The key is not included.
- Never commit or share the API key.

VERIFICATION:
- Homepage and existing logo
- Choice of Pro People audio player (manual playback only)
- PPF pricing page (Sguard Clear: 5, 7 and 10 Year; one Sguard section)
- /privacy/ and /terms/
- Test-host /api/google-reviews response after adding the secret

This package is not deployed. Do not attach production custom domains.
