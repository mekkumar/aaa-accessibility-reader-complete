# Kumar AAA Accessibility Reader

A free, static website accessibility auditing application. It accepts a public page URL and requests a real Lighthouse accessibility audit through the Google PageSpeed Insights API.

## What is included

- Complete responsive single-page application (`index.html`)
- Mobile and desktop Lighthouse strategies
- Live PageSpeed Insights API integration (no demo scores)
- Accessibility score and passed / failed / manual-review counts
- Expandable audit details and affected-element examples when Lighthouse supplies them
- Filters for failed, passed, and manual-review audits
- JSON and CSV report downloads
- Browser print-to-PDF
- Input validation, request timeout, API error handling
- No application server, database, build tool, or paid dependency

## Run locally

You can open `index.html` directly in a modern browser. For a local web server:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Deploy on GitHub Pages

1. Create a public GitHub repository named `kumar-aaa-accessibility-reader`.
2. Upload `index.html`, `README.md`, and `LICENSE` to the repository root.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

## Deploy on Cloudflare Pages

1. Push these files to GitHub.
2. In Cloudflare Dashboard open **Workers & Pages → Create → Pages → Connect to Git**.
3. Select this repository.
4. Choose framework preset **None**.
5. Leave build command empty.
6. Set build output directory to `/` (repository root).
7. Deploy.

## Scanner API

The browser calls:

`https://pagespeedonline.googleapis.com/pagespeedonline/v5/runPagespeed`

with `url`, `category=accessibility`, `strategy=mobile|desktop`, and `locale=en`.

Google documents that PageSpeed Insights can be used without an API key, while recommending a key for frequent automated queries. Public no-key usage is subject to Google's availability and quota/rate limits. For a higher-volume deployment, create a Google Cloud project, enable PageSpeed Insights API, create an API key, and restrict it to the PageSpeed Insights API. Do not commit credentials to this repository. A key placed in static browser code is public, so it must be restricted appropriately.

## Important scope and limitations

- One public page is scanned per request; this does not crawl an entire website.
- Pages behind login, bot protection, geo restrictions, or strict network policies may fail.
- Lighthouse runs in Google's infrastructure; it is not a browser-based test of the visitor's current session.
- The score is a Lighthouse category score, not a WCAG compliance percentage.
- Automated checks do not prove WCAG 2.2 A, AA, or AAA conformance. Manual keyboard, screen-reader, zoom/reflow, content and human review are necessary.
- The initial application displays Lighthouse's available accessibility audits. It does not claim that every WCAG criterion is automatically tested.
- Google controls the API quota, availability, and response format.

## Privacy

The app does not have its own server or database. When the user clicks Scan, the entered URL is sent to Google's PageSpeed Insights API for analysis. Do not scan private or confidential URLs.

## License

MIT. See `LICENSE`.
