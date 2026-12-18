# AutoList for Facebook Marketplace 🛒

> **A free, privacy-first Chrome Extension (Manifest V3) that automates Facebook Marketplace listing forms from CSV/Excel inventories and local or Google Drive images.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Install-4285F4?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/afdppdobpjmokfhdpjjjfbkpicdgehfa)
[![Weekly Active Users](https://img.shields.io/badge/Users-650%2B%20Weekly%20Active-brightgreen.svg)](https://chromewebstore.google.com/detail/afdppdobpjmokfhdpjjjfbkpicdgehfa)
[![Manifest: V3](https://img.shields.io/badge/Manifest-V3-orange.svg)]()
[![Privacy: 100% Client--Side](https://img.shields.io/badge/Privacy-100%25%20Client--Side-success.svg)]()

---

## 🌟 Overview

Listing dozens or hundreds of items on Facebook Marketplace manually is tedious and error-prone. **AutoList** streamlines bulk listing preparation and form entry directly inside your browser — free, open source, and with zero backend servers.

Published on the [Chrome Web Store](https://chromewebstore.google.com/detail/afdppdobpjmokfhdpjjjfbkpicdgehfa) (serving **650+ weekly active users**), **AutoList** keeps your inventory data completely on your own device.

### Key Features (v2.2.0)

- **Bulk CSV & Excel (`.xlsx`) Import**: Parse inventories via bundled PapaParse & SheetJS with delimiter auto-detection and multi-column handling.
- **Full-Page Import & Mapping Workshop** (`workshop.html`): Inspect rows, review smart column-to-Marketplace attribute mappings (`fieldMapper.js`), and manage description assembly (`descriptionAssembly.js`).
- **Smart Image Matching & Optional Drive Import**: Pair local photos automatically using filename conventions (`imageMatcher.js`), or fetch images from user-supplied Google Drive links (`imageUrlImporter.js`).
- **One-Click Marketplace Form Auto-Fill**: Fill titles, prices, categories, conditions, descriptions, extra details, and upload images directly into `facebook.com/marketplace/create/listing`.
- **100% Client-Side Storage**: All inventories and image blobs stay in your browser's local `IndexedDB` and `chrome.storage.local`. Zero analytics, zero telemetry, zero remote databases.

---

## 🚀 Installation

### Option 1: Chrome Web Store (Recommended)

Install directly from the **[Chrome Web Store](https://chromewebstore.google.com/detail/afdppdobpjmokfhdpjjjfbkpicdgehfa)**.

### Option 2: Load Unpacked from Source

1. Clone this repository:
   ```bash
   git clone https://github.com/landerhe/marketplace_chrome_extension.git
   ```
2. Open Google Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode** (toggle in the top-right corner).
4. Click **Load unpacked**.
5. Select the `marketplace_chrome_extension` folder.
6. Pin the **AutoList** icon to your Chrome toolbar.

---

## ⚡ Quick Start

1. **Prepare your inventory file**: Check out [`samples_for_dev/sample_products.csv`](samples_for_dev/sample_products.csv) or read [HELP.md](HELP.md#csv-format-guide).
2. **Name your images**: Use the convention `Row{number}_{identifier}_{number}.{ext}` (e.g., `Row1_Oak_Table_1.jpg`).
3. Open the Facebook Marketplace listing creation page:
   `https://www.facebook.com/marketplace/create/listing`
4. Click the **AutoList** icon in the Chrome toolbar (or open the full-page **Import & mapping** workshop).
5. Upload your CSV/Excel file and drag in your product images.
6. Select an item from the list and click **Fill Form**.

---

## 🔐 Permissions Explained

| Permission / Host | Purpose |
| :--- | :--- |
| `activeTab` | Grants temporary access to the active Facebook Marketplace tab only when you trigger AutoList. |
| `scripting` | Injects `content.js` into the Marketplace listing form tab to populate fields and attach images. |
| `storage` & `unlimitedStorage` | Stores parsed listing rows and local image blobs inside browser storage without hitting small default quotas. |
| Google Drive hosts (`drive.google.com`, `drive.usercontent.google.com`, `docs.google.com`, `*.googleusercontent.com`) | Used **only** when your spreadsheet includes Google Drive image URLs that you explicitly ask AutoList to import (`imageUrlImporter.js`). |

---

## 📁 Repository Structure

```text
marketplace_chrome_extension/
├── manifest.json            # Manifest V3 extension configuration (v2.2.0)
├── popup.html / popup.js    # Extension popup UI & quick-fill workflow
├── workshop.html / .js      # Full-page bulk import, inspection & column mapper
├── content.js               # Injected DOM filler for Facebook Marketplace forms
├── csvParser.js             # Resilient CSV parser wrapper
├── csvProcessing.js         # Row normalization & column extraction
├── descriptionAssembly.js   # Listing description builder from mapped fields
├── fieldMapper.js           # Column-to-Marketplace attribute mapping
├── imageMatcher.js          # Filename regex matcher & IndexedDB image binder
├── imageUrlImporter.js      # Optional Google Drive image URL importer
├── storageManager.js        # Local IndexedDB & chrome.storage persistence
├── utils.js                 # Shared helper utilities
├── lib/                     # Bundled PapaParse v5.4.1 & SheetJS (xlsx.min.js)
├── icons/                   # Extension & favicon icon assets
├── samples_for_dev/         # Sanitized sample CSV & Marketplace DOM reference HTML
├── input.html               # Sanitized Marketplace "Item for sale" DOM reference
├── HELP.md                  # Comprehensive CSV format & troubleshooting guide
├── CONTRIBUTING.md          # Local development & PR guidelines
├── SECURITY.md              # Privacy model & vulnerability reporting
└── LICENSE                  # MIT License
```

---

## 📦 Third-Party Libraries

- **[PapaParse v5.4.1](https://www.papaparse.com/)** (`lib/papaparse.min.js`) — MIT License
- **[SheetJS (`xlsx.min.js`)](https://sheetjs.com/)** (`lib/xlsx.min.js`) — Bundled client-side `.xlsx` parser

---

## 🗺️ Roadmap & Maintenance

Ongoing maintenance focuses on:
- Keeping DOM selectors resilient as Facebook Marketplace updates its listing form UI
- Expanding automated unit tests for CSV parsing, field mapping, and image matching
- Streamlining release verification and documentation updates

---

## 🤝 Contributing

Contributions are welcome! Facebook Marketplace occasionally changes form attributes and layout structure — issue reports with sanitized DOM snippets and pull requests are especially helpful. See [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

---

## 🛡️ Security & Privacy

- **Zero Remote Tracking**: AutoList does not connect to any analytics, ad network, or external backend database.
- **Local Storage Only**: Product CSV/Excel files and images stay inside your browser's local `IndexedDB` and `chrome.storage.local`.
- To report a security issue, please see [SECURITY.md](SECURITY.md).

---

## 🔗 Related Open-Source Projects

- **[YouTube Transcript Extractor](https://github.com/landerhe/youtube-transcript-extractor)** — MIT-licensed Manifest V3 Chrome Extension to extract and batch-export YouTube transcripts (600+ weekly active users).
- **[Live2Still](https://github.com/landerhe/Live2Still)** — MIT-licensed privacy-first native Swift/SwiftUI iOS app for converting Apple Live Photos to lightweight stills.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
