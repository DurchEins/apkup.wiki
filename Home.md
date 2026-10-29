# 📖 Welcome to the Official ApkUp Wiki

Welcome to the central knowledge base and documentation for **ApkUp**!  
Every guide in this Wiki follows a **multi-level structure**:
- 🟢 **Part 1 (Explained Simply for Everyone):** Step-by-step instructions in plain, everyday language without technical jargon.
- 💻 **Part 2 (Technical Documentation for Experts & Power Users):** Deep-dive explanations covering architecture, security mechanisms, cryptography, and Android system interfaces.
- ❓ **Part 3 & 4 (Comprehensive FAQs, Troubleshooting & Official Links):** Practical solutions for common real-world pitfalls and further resources.

---

## 📚 Available Guides & Manuals

### 1. [⚡ Shizuku & Silent Background Installations](https://github.com/DurchEins/apkup/wiki/Shizuku-&-Background-Installation)
- **For Beginners:** What is Shizuku, why does it save you from confirming every single update manually, and how do you set it up in 2 minutes completely without Root and without a PC?
- **For Experts:** Dual-path installation pipeline, Binder IPC, `pm install-create -r -i com.android.vending` (Play Store attribution), and Android 14+ Background Activity Launch (BAL) resilience.
- **Practical Help:** Solutions for Xiaomi/HyperOS, Samsung, and OnePlus when Wireless Debugging hangs or Shizuku gets killed in the background.

---

### 2. [🌐 Update Sources, Repository Linking & Signature Protection](https://github.com/DurchEins/apkup/wiki/Update-Sources,-Repository-Linking-&-Signature-Protection)
- **For Beginners:** Overview of all 5 sources (*Google Play Store, APKMirror, IzzyOnDroid, GitHub, GitLab*), direct in-app downloads from APKMirror, how digital app signatures protect you against tampered updates, and how to link custom GitHub/GitLab projects.
- **For Experts:** Parallel multi-source aggregation, cryptographic SHA-1/SHA-256 certificate verification, hardened `.apkm` split extraction (Zip-Slip protection), and automatic HTTP 429 session rotation for the Google Play Store.
- **Practical Help:** What to do on `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, APKMirror `404 Not Found`, GitHub rate limits, or source check errors (`DNS`, `Timeout`, `HTTP 401/403/429/5xx`).

---

### 3. [🛠️ App Management, Filters, Background Checks & Backup/Restore](https://github.com/DurchEins/apkup/wiki/App-Management,-Filters,-Background-Checks-&-Backup)
- **For Beginners:** The difference between *"Skip this version"* and *"Ignore app permanently"*, handling pre-installed system apps, automatic background update checks, and how to transfer your settings to a new phone.
- **For Experts:** Package-wide exclusion vs. `versionCode` pinning, battery-friendly job scheduling via Android `WorkManager`, persistent update snapshot cache, and the JSON backup format using the Android Storage Access Framework (SAF).
- **Practical Help:** Why background notifications might not arrive (Android 13+ permission & OEM battery optimization) and how to safely edit the `.json` backup file in a text editor.

---

## 🔗 Quick Start & Project Links
- 🏠 **[Back to the ApkUp Project Homepage (README)](https://github.com/DurchEins/apkup)**
- 📦 **[Download the Latest ApkUp Version (GitHub Releases)](https://github.com/DurchEins/apkup/releases)**
- 🐛 **[Report a Bug or Suggest a Feature (GitHub Issues)](https://github.com/DurchEins/apkup/issues)**
- 🛡️ **[Security Policy (SECURITY.md)](https://github.com/DurchEins/apkup/blob/main/SECURITY.md)**
