# Security & Privacy Policy

## Privacy Guarantee

**AutoList for Facebook Marketplace** operates 100% locally in your browser:
- No analytics, telemetry, or external backend servers.
- Inventory rows and image blobs are stored locally in `IndexedDB` and `chrome.storage.local`.
- Network requests occur only if a user explicitly imports images from Google Drive URLs via `imageUrlImporter.js`.

## Reporting a Vulnerability

If you discover a security or privacy vulnerability (such as unsafe CSV/HTML handling or unintended data exposure):

1. Please **do not** publish exploit details publicly before a fix is released.
2. Report privately via [GitHub Security Advisories](https://github.com/landerhe/marketplace_chrome_extension/security/advisories/new).
3. Include reproduction steps, affected files, and the extension version from `manifest.json`.
