# LentB2B | GENFEN 8455P

A Persian (RTL), responsive single-page static reference for Turkish GENTAŞ KİMYA powdered phenolic novolac resin. It includes buyer-intent SEO metadata, technical reference values, a purely mathematical comparison between GENFEN reference values and user-entered second-resin values, and a WhatsApp inquiry composer.

## اجرا / Run locally

Open `index.html` in a browser or serve this folder:

```sh
python -m http.server 8000
```

Open http://localhost:8000. No JavaScript dependencies, backend, external fonts, analytics, or third-party scripts are required.

## انتشار / Deployment

This repository contains two variants: the full buyer inquiry demo in the root, provided as downloadable source, and a noncommercial educational specification checker under `docs/`. GitHub Pages is configured from **main → /docs** for the educational project only. It compares GENFEN 8455P's listed reference values with user-entered values for a second resin. It does not place orders, process transactions, collect leads, or open sales messaging. Do not deploy the commercial inquiry variant to GitHub Pages; use a suitable business hosting service for that source. See [GitHub Pages usage limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits).

## Reference and claims

The numbers on the page are the seller-provided specification-sheet values, NOT a certified analysis of the batch shown in the label. The supplied label reads 02.10.2026, batch 2026-3478. All technical values and suitability should be confirmed against the proposed batch COA and production trial. No acceptance limits or compatibility guarantees are inferred. The seller describes the wholesale offer as under-market; no price or stock tonnage is invented.

## Privacy and communications

Values entered into the calculator and inquiry form stay in the browser. No data is stored, logged or transmitted automatically; the buyer reviews their request and chooses to open WhatsApp before sending. Inquiry destination: +98 992 844 4797. Sales call: 0935 554 5360.

## Test checks

- RTL and responsive phone/desktop layout.
- Compare entered second-resin values side by side with GENFEN references: equal values show zero deltas, and synthetic differing values show signed deltas with the correct units (for example 10% HEXA gives +0.97 percentage points).
- Reject negative values, percentages over 100, and malformed input.
- Omit blank fields, show an error when no values are entered, and ensure clear removes results.
- Enter ۲۵۰ kilograms, Tehran, brake-pad use: generated Persian inquiry has these exact fields; WhatsApp opens a prefilled message, never sends automatically.
- Buyer can copy text and change inputs.
- Product reference links use the seller's existing Blogger and YouTube pages.

This repository contains public-facing product information only, no customer data.
