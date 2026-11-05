# 📖 Welcome to the Official ApkUp Wiki

Welcome to the central knowledge base and documentation for **ApkUp**!  
Every guide in this Wiki is crafted to serve both regular users and developers:
- 🟢 **Part 1 (Explained Simply for Everyone):** Step-by-step instructions in plain, everyday language without technical jargon.
- 💻 **Part 2 (Technical Documentation for Experts & Power Users):** Deep-dive explanations covering architecture, security mechanisms, cryptography, and Android system interfaces.
- ❓ **Part 3 & 4 (Comprehensive FAQs, Troubleshooting & Self-Help):** Practical solutions for common real-world error codes, setup edge cases, and best practices.

---

## 📚 Available Guides & Manuals

### 1. [⚡ Shizuku & Silent Background Installations](https://github.com/DurchEins/apkup/wiki/Shizuku-&-Background-Installation)
- **For Beginners:** What is Shizuku, why does it save you from confirming every single update dialog manually, and how do you set it up in 2 minutes completely without Root and without a PC?
- **Quick Setup Guide:** [Setting up Shizuku](https://github.com/DurchEins/apkup/wiki/Setting-up-Shizuku) (Wireless Debugging, USB ADB, and Root walkthroughs).
- **For Experts:** Dual-path installation pipeline, Binder IPC, `pm install-create -r -i com.android.vending` (Play Store attribution), and Android 14+ Background Activity Launch (BAL) resilience.
- **OEM Troubleshooting:** Specific guides for Xiaomi / HyperOS, Samsung One UI, and OnePlus background optimizations.

---

### 2. [🌐 Update Sources, Repository Linking & Signature Protection](https://github.com/DurchEins/apkup/wiki/Update-Sources,-Repository-Linking-&-Signature-Protection)
- **For Beginners:** Overview of all update sources (*Google Play Store, APKMirror, IzzyOnDroid, F-Droid, GitHub, GitLab*), direct in-app downloads, how digital app signatures protect you against tampered updates, and how to link custom repositories.
- **For Experts:** Parallel multi-source aggregation, cryptographic SHA-1/SHA-256 certificate verification, hardened `.apkm` split extraction (Zip-Slip protection), and automatic HTTP 429 session rotation for the Google Play Store.
- **Self-Help Catalog:** What to do on `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, APKMirror `404 Not Found`, GitHub rate limits, or connection errors (`DNS`, `Timeout`, `HTTP 401/403/429/5xx`).

---

### 3. [🛠️ App Management, Filters, Background Checks & Backup/Restore](https://github.com/DurchEins/apkup/wiki/App-Management,-Filters,-Background-Checks-&-Backup)
- **For Beginners:** The difference between *"Skip this version"* and *"Ignore app permanently"*, handling pre-installed system apps, automatic background update checks, and how to transfer your settings to a new phone.
- **For Experts:** Package-wide exclusion vs. `versionCode` pinning, battery-friendly job scheduling via Android `WorkManager`, persistent update snapshot cache, and the JSON backup format using the Android Storage Access Framework (SAF).
- **Practical Help:** Why background notifications might not arrive (Android 13+ permission & OEM battery optimization) and how to safely edit the `.json` backup file in a text editor.

---

### 4. [🔄 Obtainium Migration & Sync Guide](https://github.com/DurchEins/apkup/wiki/Obtainium-Migration-&-Sync-Guide)
- **Migrating from Obtainium:** Complete walkthrough for importing your Obtainium setup (`obtainium_export.json`) directly into ApkUp with automatic source mapping (GitHub, GitLab, IzzyOnDroid, F-Droid, APKMirror).
- **Conflict Resolution & Signatures:** How ApkUp verifies app certificates against currently installed packages before importing to prevent update failures.
- **Cross-Sync & Backup:** Maintaining backups, JSON structure, and synchronizing between devices without losing custom repository links.

---

### 5. [📦 F-Droid & Index V2 Repositories](https://github.com/DurchEins/apkup/wiki/F-Droid-&-Index-V2-Repositories)
- **Modern Streaming Architecture:** How ApkUp processes modern F-Droid `index-v2.json` repositories via efficient streaming JSON parsing with minimal memory overhead.
- **IzzyOnDroid Integration:** Full compatibility with IzzyOnDroid, APK signature matching, and instant detection of newer release channels.
- **Adding Custom Repositories:** Step-by-step instructions for adding custom third-party F-Droid repositories and mirror endpoints.

---

### 6. [🔑 Configuring GitHub & GitLab Tokens](https://github.com/DurchEins/apkup/wiki/Configuring-GitHub-&-GitLab-Tokens)
- **Overcoming Rate Limits:** Raise GitHub's hourly rate limit from 60 to **5,000 requests per hour** with a free Personal Access Token.
- **GitLab Support:** Access private or enterprise repositories and multi-level subgroups (`group/subgroup/project`) using a GitLab Access Token with `read_api` scope.
- **One-Tap Token Verification:** How to use the built-in **Test Token** (🔑) feature in ApkUp's source settings to instantly confirm token validity.

---

### 7. [🚨 Troubleshooting Source Errors & Error Codes](https://github.com/DurchEins/apkup/wiki/Troubleshooting-Source-Errors)
- **Direct Error Resolution:** Instant explanation and self-help guides for every error badge shown in ApkUp:
  - `DNS Resolution Failed` / `UnknownHostException`
  - `Connection Timeout` / `SocketTimeoutException`
  - `HTTP 401 Unauthorized` / `HTTP 403 Forbidden` / `HTTP 429 Too Many Requests`
  - `HTTP 404 Not Found` & APKMirror variant indexing delays
  - `INSTALL_FAILED_UPDATE_INCOMPATIBLE` (Signature Conflicts)
  - `No matching release asset found` (Repository Linking)

---

## 🔗 Quick Start & Project Links
- 🏠 **[Back to the ApkUp Project Homepage (README)](https://github.com/DurchEins/apkup)**
- 📦 **[Download the Latest ApkUp Version (GitHub Releases)](https://github.com/DurchEins/apkup/releases)**
- 🐛 **[Report a Bug or Suggest a Feature (GitHub Issues)](https://github.com/DurchEins/apkup/issues)**
- 🛡️ **[Security Policy (SECURITY.md)](https://github.com/DurchEins/apkup/blob/main/SECURITY.md)**
