# E2E Results Viewer

A lightweight Deno app for serving and viewing an end-to-end test report as a polished HTML page. It is designed to display detailed test outcomes, pass/fail summaries, grouped fixtures, and a print-friendly layout for sharing results.

## What it does

- Renders a rich E2E test report from the bundled HTML document
- Shows summary statistics for total, passed, failed, pass rate, and total runtime
- Groups results by feature area, suite, and fixture for easier review
- Includes a print-friendly header and layout for exporting reports to PDF

## Stack

- Deno
- TypeScript
- Static HTML and CSS

## Run locally

1. Install Deno if you do not already have it.
2. Start the local server:

   ```bash
   deno task dev
   ```

3. Open the app in your browser at:

   ```text
   http://localhost:8000
   ```

## Project structure

- [index.html](index.html) — the report UI and styling
- [main.ts](main.ts) — the Deno server entry point
- [deno.json](deno.json) — task configuration and dependencies

## Notes

This project is intended as a simple report viewer for E2E test output. If you want to use it with your own data, replace or regenerate the report content in [index.html](index.html) with your latest results.