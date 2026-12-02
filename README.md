# PLCY site pages

Standalone HTML pages for plcy.app. Each file is self-contained: styles, scripts, logo and images are inline, so a page works when opened directly or served from any static host.

| Path | Page |
|---|---|
| `index.html` | Homepage for the PLCY AI security gateway (V1 planned Q1 2027) |
| `invest/index.html` | Public investor teaser |
| `invest/signin/index.html` | Investor sign-in, email and access password |
| `invest/access/index.html` | Investor portal, the page shown after sign-in |

## Notes

- **Waitlist form (homepage):** set `WL.endpoint` in the page script to a handler that accepts `POST {email, use_case, source}` and answers `GET` with `{"count": N}`. Until then the form tells visitors to email info@plcy.app.
- **Sign-in page:** posts `{email, password}` to `/api/signin` and then opens `/invest/access`. The server checks the password. The password is not stored in this repo or in the page.
- **Sample data:** the homepage dashboard and the interactive demo use sample data and run in the browser. They are labeled as illustrative on the page.
- **Request-access popup (sign-in page):** set `REQUEST_ENDPOINT` in the page script to a handler that accepts `POST {name, email, firm}`. Until then it opens the visitor's email app with the request filled in, addressed to info@plcy.app.
- **Investor portal page:** a standalone file has no access check of its own. Serve `invest/access/index.html` only after sign-in. Its contact form opens the visitor's email app until `ENDPOINT` is set in the page script, and its three document links point to `/downloads/` on plcy.app.
