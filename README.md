# Leads Tracker

A lightweight Chrome Extension that allows users to save and manage interesting website URLs directly from their browser.

## Features

- Save website URLs manually.
- Save the currently active browser tab.
- Store leads using browser Local Storage.
- Display saved URLs as clickable links.
- Delete all saved leads.

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Chrome Extension APIs (Manifest V3)
- Local Storage
- Vite

## Project Structure

```text
Leads-Tracker/
├── index.html
├── index.css
├── index.js
├── manifest.json
├── icon.png
├── package.json
└── vite.config.js
```

## Installation

**1. Clone the repository**

```bash
git clone https://github.com/manas-verma11/Leads-Tracker.git
cd Leads-Tracker
```

**2. Install dependencies**

```bash
npm install
```

**3. Load the extension in Chrome**

1. Open `chrome://extensions/`.
2. Enable Developer Mode.
3. Click **Load unpacked**.
4. Select the project folder.

## Usage

- Enter a website URL and click **SAVE INPUT**.
- Click **SAVE TAB** to save the currently active tab.
- Click a saved link to open the website.
- Double-click **DELETE ALL** to remove all saved leads.

## Author

**Manas Verma**

- [GitHub](https://github.com/manas-verma11)
- [LinkedIn](https://linkedin.com/in/manas-verma-b7444b203)