# Statement Sieve

Statement Sieve converts a bank statement PDF into a CSV you can open in a spreadsheet, for anyone who wants their transactions in rows without sending the statement to a third party.

Live site: https://christopherlaughlin.github.io/statement-sieve/ (the URL used in `site/robots.txt` and `site/sitemap.xml`).

## What it does

- Reads one or more statement PDFs in the browser and extracts transactions as Date, Description, Amount and Balance columns. Money out is negative, money in is positive.
- Several PDFs are combined and sorted by date.
- Finds rows by pattern (a date, a description and amount columns) rather than per-bank templates. Several date formats and `,` or `.` decimal styles are recognised, and there is a date-order setting for ambiguous dates.
- Exports a CSV, or copies the rows as tab-separated text for pasting into a spreadsheet. CSV cells starting with formula characters are escaped.
- Needs a PDF with real text. Scanned or photographed statements are not supported (there is no OCR), and password-protected PDFs are rejected.
- Free preview: only the first rows (`freeRows` in `site/config.js`, currently 10) are shown and exported. An unlock key removes the limit. The key is checked in the browser against a SHA-256 hash in `site/config.js`. `checkoutUrl` is currently empty, so the buy button is disabled.

Always check the output against your statement. Unusual layouts can be misread.

## Run locally

```
npm install
npm run serve
```

This serves `site/` at http://localhost:4173 (it runs `npx --yes serve site -l 4173`). The site is plain static files with no build step.

## Run the tests

```
npm install
npm test
```

This generates sample PDFs (`test/make-samples.mjs`, using pdfkit) and then checks that the parser produces the expected rows and CSV escaping (`test/run.mjs`).

## How data is handled

- The PDF is read in your browser with the bundled pdf.js (`site/vendor/`). The app code makes no upload requests. The only `fetch` loads the bundled sample PDF from the same site.
- `site/index.html` sets a Content Security Policy with `connect-src 'self'`, so the page cannot contact other sites.
- The site has no server component, analytics or cookies in this repo.
- The only thing stored is the unlock key, in `localStorage`, if you enter one. Statement contents are kept in memory only.
