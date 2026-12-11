PRO DETAILERS V4.32 — ISOLATED TEST PACKAGE

This package has NOT been deployed to the production website.

Test only in a separate GitHub repository and a NEW Cloudflare Worker / isolated test environment. Do not select or modify the existing production Worker or its custom domains.

If testing the Google Reviews API route, configure the Worker secret GOOGLE_PLACES_API_KEY in the isolated test Worker. The key is intentionally not included in this package. Never paste the key into chat or commit it to GitHub.

After test deployment, verify at minimum:
- Homepage design and PRO DETAILERS logo
- Choice of Pro People audio player (manual play only)
- PPF pricing page: one section per brand and Sguard 7 Year warranty
- /privacy/ and /terms/ routes and redirects
- Sitemap and canonical host
- Google Reviews API response

Do not connect this test package to production domains until all checks pass and the production deployment plan is separately reviewed.
