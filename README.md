# SL Prayer Time

Prayer times for Sri Lanka. Web UI and scripts to work with [ACJU](https://www.acju.lk/prayer-times/) prayer time PDFs.

## Live site

[https://srilankasalahtimes.com](https://srilankasalahtimes.com)

## Project structure

- **`ui/`** — Next.js app: today’s prayer times, next prayer countdown, mobile-friendly UI.
- **`one-of-scripts/`** — One-off scripts (e.g. download/parse ACJU PDFs).

## Run the app

```bash
cd ui
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Copy prayer times

A small **copy** icon in the footer, next to the copyright line, opens a window that builds a message ready to paste into WhatsApp.

- Choose the date. It starts on tomorrow.
- Choose the regions to include.
- Check the preview, then press **Copy to clipboard**.

## Scripts

From `one-of-scripts/` you can run scripts to fetch or process ACJU prayer time PDFs. See comments in each script for usage.
