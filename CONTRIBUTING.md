# Contributing to AutoList for Facebook Marketplace

Thank you for helping improve **AutoList**!

## Development Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/landerhe/marketplace_chrome_extension.git
   cd marketplace_chrome_extension
   ```
2. Open `chrome://extensions/` in Google Chrome, enable **Developer mode**, and click **Load unpacked** pointing to the repository root.
3. Reload the extension from `chrome://extensions/` whenever you edit `manifest.json`, `popup.*`, `workshop.*`, or helper scripts.

## Verification Checklist

- Validate `manifest.json` and check JavaScript syntax before opening a PR:
  ```bash
  node -e 'JSON.parse(require("fs").readFileSync("manifest.json", "utf8"))'
  for f in *.js; do node --check "$f"; done
  ```
- Test importing [`samples_for_dev/sample_products.csv`](samples_for_dev/sample_products.csv) via both `popup.html` and `workshop.html`.
- Verify image matching and form auto-fill against `https://www.facebook.com/marketplace/create/listing` without sending personal data in PR fixtures.

## Sanitized Fixtures Policy

Never commit real personal inventory spreadsheets, customer details, or authenticated Facebook session HTML in issues or pull requests. Use sanitized examples matching [`samples_for_dev/`](samples_for_dev/).
