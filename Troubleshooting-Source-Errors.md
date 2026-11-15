# 🛠️ Troubleshooting Source Errors in ApkUp

When checking for updates or downloading app packages, ApkUp communicates with multiple remote repository providers (Google Play Store, APKMirror, IzzyOnDroid, F-Droid, GitHub, and GitLab). If a connection fails or an update cannot be installed, ApkUp provides instant error badges and deep links to this troubleshooting guide.

---

## 📑 Quick Navigation

* [1. Understanding the Error Types](#1-understanding-the-error-types)
* [2. Network & Connectivity Issues (DNS & Timeouts)](#2-network--connectivity-issues-dns--timeouts)
* [3. Authentication & Rate Limits (HTTP 401, 403, 429)](#3-authentication--rate-limits-http-401-403-429)
* [4. Server & Availability Errors (HTTP 404, 500, 502, 503)](#4-server--availability-errors-http-404-500-502-503)
* [5. APKMirror Cloudflare Challenges & Browser Fallback](#5-apkmirror-cloudflare-challenges--browser-fallback)
* [6. Installation & Signature Conflicts (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`)](#6-installation--signature-conflicts-install_failed_update_incompatible)
* [7. Custom Repository Linking (GitHub / GitLab / Obtainium)](#7-custom-repository-linking-github--gitlab--obtainium)
* [8. Diagnostic Checklist](#8-diagnostic-checklist)

---

## 1. Understanding the Error Types

ApkUp categorizes errors into two main groups:
1. **Network & Source Check Failures:** The remote server could not be reached, rejected the request, or returned an HTTP error code.
2. **Package & Installation Failures:** The APK file was downloaded successfully, but Android's Package Manager or ApkUp's cryptographic verification rejected the package (e.g., signature mismatch or corrupted download).

---

<a id="41-dns-error--server-unreachable"></a>
<a id="2-network--connectivity-issues-dns--timeouts"></a>
## 2. Network & Connectivity Issues (DNS & Timeouts)

### DNS Resolution Failed (`UnknownHostException`)
* **Symptom:** The error message displays `UnknownHostException: dns lookup failed` or `Unable to resolve host`.
* **Cause:** Your device cannot translate the domain name (e.g., `api.github.com` or `gitlab.com`) into an IP address. This typically happens when using Private DNS (DoH/DoT), VPN ad-blockers (such as AdGuard, NextDNS, or Pi-hole), or when switching between Wi-Fi and mobile data.
* **Solution:**
  1. Verify your Internet connection by opening a webpage in your browser.
  2. If using a custom Private DNS in Android Settings (**Settings ➔ Network & Internet ➔ Private DNS**), temporarily set it to *Automatic* to test if the DNS provider is blocking the host.
  3. If using an ad-blocking VPN, verify that the repository domains (`github.com`, `gitlab.com`, `apkmirror.com`, `apt.izzysoft.de`) are not on your blocklist.

<a id="42-network-timeout--connection-timed-out"></a>
### Connection Timeout (`SocketTimeoutException`)
* **Symptom:** `SocketTimeoutException: timeout` or `Read timed out`.
* **Cause:** The remote server took too long to respond. This is common during peak traffic hours on community mirrors or when on high-latency mobile connections.
* **Solution:**
  1. Swipe down on the **Updates** screen to trigger a fresh check.
  2. Under **Settings ➔ Network**, ensure that your connection is stable.
  3. If only one specific source times out repeatedly, you can temporarily disable that source under **Settings ➔ Sources** while keeping other sources active.

---

<a id="43-auth-error--rate-limit-http-401--403--429"></a>
## 3. Authentication & Rate Limits (HTTP 401, 403, 429)

<a id="310-common-error-github-updates-are-temporarily-not-found-http-403-rate-limit"></a>
### GitHub Rate Limit Exceeded (`HTTP 403 Forbidden`)
* **Symptom:** `HTTP 403: API rate limit exceeded`.
* **Cause:** GitHub allows only **60 unauthenticated requests per hour per IP address**. If you track multiple GitHub-hosted apps or share an IP (e.g., public Wi-Fi or VPN), this limit is quickly exhausted.
* **Solution:**
  * Add a **GitHub Personal Access Token** in ApkUp! A personal token raises your rate limit from 60 to **5,000 requests per hour**.
  * Follow our step-by-step guide: [Configuring GitHub & GitLab Tokens](https://github.com/DurchEins/apkup/wiki/Configuring-GitHub-&-GitLab-Tokens).
  * In ApkUp, navigate to **Settings ➔ Sources ➔ GitHub Token**, paste your token, and tap the **Test** button (🔑).

<a id="39-common-error-google-play-store-download-fails-http-429-or-paid-apps"></a>
### Google Play Store Rate Limit (`HTTP 429 Too Many Requests`)
* **Symptom:** `HTTP 429: Too Many Requests` or Google Play download failure.
* **Cause:** Google Play anonymous dispenser tokens are rate-limited when multiple requests originate from the same IP block, or the app is a paid/restricted app that cannot be downloaded without personal license credentials.
* **Solution:**
  1. Wait 5–10 minutes; ApkUp automatically attempts dispenser token renewal and exponential backoff.
  2. Switch the primary update source for that app to **APKMirror** or **GitHub/GitLab** if available.

### GitLab Authentication Error (`HTTP 401 Unauthorized`)
* **Symptom:** `HTTP 401 Unauthorized`.
* **Cause:** The linked repository is private, belongs to an internal organization, or the stored GitLab token has expired.
* **Solution:**
  * Go to **Settings ➔ Sources ➔ GitLab Token** and verify your Personal Access Token.
  * Ensure the token has the `read_api` scope enabled in your GitLab profile settings.

---

<a id="44-server-error--not-found-http-404--500--502--503"></a>
## 4. Server & Availability Errors (HTTP 404, 500, 502, 503)

<a id="38-common-error-apkmirror-shows-an-update-but-the-webpage-says-404-not-found"></a>
### APKMirror `404 Not Found`
* **Symptom:** ApkUp shows that an update exists on APKMirror, but clicking download results in `404 Not Found`.
* **Cause:** APKMirror sometimes indexes an upcoming release RSS entry before all variant APK files are fully propagated to their global CDN edges.
* **Solution:**
  * Wait 15–30 minutes until APKMirror finishes distributing the APK across all CDN nodes.
  * Tap the app card and select *Open in Browser* to check if APKMirror has published the release assets.

### Upstream Server Errors (`HTTP 500, 502, 503, 504`)
* **Symptom:** `502 Bad Gateway`, `503 Service Unavailable`, or `504 Gateway Timeout`.
* **Cause:** The repository provider (e.g., IzzyOnDroid server or GitLab instance) is temporarily undergoing maintenance or experiencing an outage.
* **Solution:**
  * No action required on your device. These errors resolve automatically once the provider's server recovers.

---

<a id="45-apkmirror-cloudflare-protection--browser-fallback"></a>
## 5. APKMirror Cloudflare Challenges & Browser Fallback

* **Symptom:** APKMirror download shows a browser fallback prompt or captcha notice.
* **Cause:** Cloudflare bot mitigation detects automated scraping patterns or flags certain VPN/proxy IP ranges.
* **Solution:**
  * When Cloudflare triggers a security check during a download, ApkUp automatically opens an in-app WebView so you can complete the verification directly inside the app; if the check still fails or runs in the background, ApkUp gracefully falls back to your device browser.
  * Complete the verification once in the WebView or browser to continue the download, or switch to your mobile connection without VPN.

---

<a id="46-installation-failed--signature-conflicts"></a>
<a id="31-why-does-apkup-sometimes-show-a-warning-icon-for-a-signature-conflict"></a>
## 6. Installation & Signature Conflicts (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`)

* **Symptom:** Android rejects the update with `INSTALL_FAILED_UPDATE_INCOMPATIBLE` or ApkUp displays a warning icon: **"Signature Mismatch"**.
* **Cause:** Android requires every app update to be signed with the **exact same cryptographic private key** as the currently installed version. If an app was originally installed from Google Play (signed by Google) and an update comes from F-Droid (signed by F-Droid) or GitHub (signed by the developer), Android strictly prohibits the update to protect against malware.
* **How to Resolve:**
  1. Tap the warning icon to inspect the installed signature vs. the update signature.
  2. If you intentionally want to switch sources (e.g., from Google Play to GitHub release), you must **uninstall the existing app first** and then install the new version.
  3. **Caution:** Uninstalling an app deletes its local app data unless backed up beforehand!

---

<a id="47-repository-linking--no-matching-apk-asset"></a>
## 7. Custom Repository Linking (GitHub / GitLab / Obtainium)

* **Symptom:** ApkUp links to a custom repository, but says *"No matching release asset found"*.
* **Cause:** The GitHub/GitLab release contains source code archives (`.tar.gz`, `.zip`) or assets for other operating systems (Windows `.exe`, Linux `.AppImage`, macOS `.dmg`), but no compatible Android `.apk` file, or the asset architecture (e.g., `arm64-v8a` vs `x86_64`) does not match your device.
* **Solution:**
  1. Open the repository's Releases page to confirm that the developer published compiled `.apk` files.
  2. If the developer uses a non-standard naming format, check the app's repository settings in ApkUp to verify the slug format:
     * GitHub: `owner/repository` (e.g. `Bnyro/TranslateYou`)
     * GitLab: `group/project` or multi-level subgroup `group/subgroup/project` (supported in v1.40.1+)

---

## 8. Diagnostic Checklist

When encountering an persistent source error, follow these quick diagnostic steps:

1. **Pull to Refresh:** Swipe down on the Updates tab to force a clean update check.
2. **Check Your IP / VPN:** If using a VPN or Private DNS, temporarily disable it to see if connectivity restores.
3. **Add Access Tokens:** If using GitHub or GitLab, ensure your personal access token is configured in **Settings ➔ Sources**.
4. **Inspect Signatures:** If an installation fails, verify that you aren't attempting to cross-update between different app stores without a clean reinstall.
5. **Report Upstream Outages:** If a source remains unavailable for >24 hours, check the provider's status page or file an issue on [ApkUp GitHub Issues](https://github.com/DurchEins/apkup/issues).
