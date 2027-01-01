# Contributing to 8020lab-browser-tools

Thank you for contributing to `8020lab-browser-tools`. Please read `CODE_OF_CONDUCT.md` before participating.

## Core Design Rules

- Each tool is a single self-contained static `index.html` with **zero backend**, **zero trackers**, and strict CSP (`connect-src 'none'`).
- Include matching `_headers`, `404.html`, and `llms.txt` files for every tool directory (plus `wrangler/<tool>.toml`).
- Verify light and dark themes at desktop (`1280px`) and mobile (`390px`) with zero console errors and zero external network requests.

## Pull Request Guidelines

- Keep edits small and self-contained; do not introduce CDNs, build steps, or analytics scripts.
- Report security issues privately to `hello@8020lab.com`.
