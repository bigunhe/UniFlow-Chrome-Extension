# UniFlow Chrome Extension

[![Repository](https://shields.io)](https://github.com/bigunhe/UniFlow-Chrome-Extension)

A Chrome extension designed specifically for the **SLIIT CourseWeb platform**. It automates the process of identifying, selecting, and bulk-downloading academic resources (lecture slides, assignments, and documents) from module pages. 

Instead of downloading files individually and organizing them manually, the extension bundles selected resources into a single **ZIP file** and tracks previously downloaded files to prevent redundancy.

---

## 🚀 Features

* **Automated Extraction:** Detects all downloadable resources within CourseWeb module pages instantly.
* **Bulk ZIP Download:** Packages selected files into a single ZIP archive to keep local directories clean.
* **Sync State Tracking:** Remembers previously downloaded files and visually disables them in the interface to prevent duplicates.
* **Non-Intrusive UI:** Injects a clean, minimalist overlay directly into the CourseWeb interface using a Shadow DOM to avoid interfering with the site's default styling.

---

## 📦 Installation

Because this extension is not currently hosted on the Chrome Web Store, it must be installed manually via Chrome's **Developer Mode**.

1. Visit the [UniFlow GitHub Repository](https://github.com/bigunhe/UniFlow-Chrome-Extension).
2. Click the green **Code** button and select **Download ZIP**.
3. Extract the downloaded ZIP file to a permanent folder on your computer.
4. Open Google Chrome and navigate to `chrome://extensions/` in the address bar.
5. Toggle **Developer mode** to the **ON** position in the top right corner.
6. Click the **Load unpacked** button in the top left.
7. Select the extracted folder (*ensure you select the root folder that contains the `manifest.json` file*).

---

## 💡 Usage

1. Log in to your **SLIIT CourseWeb** profile.
2. Navigate to any specific module page (*e.g., pages with titles starting with module codes like IT3060*).
3. A **floating widget** will appear in the bottom right corner of the browser window.
4. Click the widget to expand the file manager.
5. **Select the new files** you wish to download. Files you have downloaded previously using the extension will be grayed out and ignored.
6. Click the **download button** at the bottom of the panel.
7. The extension will fetch the files, bundle them, and output a single ZIP file to your default Chrome downloads directory.
