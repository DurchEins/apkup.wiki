# 🔑 Configuring GitHub & GitLab Personal Access Tokens

By default, ApkUp accesses public developer repositories on GitHub and GitLab anonymously. However, for active users and repositories with frequent releases, adding your own **Personal Access Token (PAT)** provides massive reliability improvements.

---

## 📑 Quick Navigation

* [1. Why Do I Need an Access Token?](#1-why-do-i-need-an-access-token)
* [2. How to Generate a GitHub Personal Access Token](#2-how-to-generate-a-github-personal-access-token)
* [3. How to Generate a GitLab Personal Access Token](#3-how-to-generate-a-gitlab-personal-access-token)
* [4. Adding and Testing Tokens in ApkUp](#4-adding-and-testing-tokens-in-apkup)
* [5. Multi-Level GitLab Subgroups (`group/subgroup/project`)](#5-multi-level-gitlab-subgroups-groupsubgroupproject)
* [6. Privacy & Security FAQ](#6-privacy--security-faq)

---

## 1. Why Do I Need an Access Token?

### GitHub Rate Limits: 60 vs. 5,000 Requests/Hour
GitHub strictly restricts anonymous API requests to **60 requests per hour per public IP address**.
* If you track 15–20 apps hosted on GitHub, checking for updates twice quickly exhausts this quota.
* If you use a VPN or public Wi-Fi, other users sharing that IP also consume your quota, leading to immediate `HTTP 403 API rate limit exceeded` errors.
* Adding a **free** GitHub Personal Access Token raises your limit immediately to **5,000 requests per hour**.

### GitLab: Private Repositories & Subgroups
While public GitLab projects can often be browsed anonymously, many developers and organizations host repositories under multi-level subgroups or private team workspaces. A GitLab token ensures ApkUp can query release tags and asset URLs reliably.

---

## 2. How to Generate a GitHub Personal Access Token

You can generate a free token in less than 2 minutes:

1. Sign in to your account at **[github.com](https://github.com)**.
2. Click your profile avatar in the top right corner and open **Settings**.
3. In the left sidebar, scroll to the bottom and click **Developer settings**.
4. Select **Personal access tokens** ➔ **Tokens (classic)** (or *Fine-grained tokens*).
5. Click **Generate new token (classic)**:
   * **Note:** Enter a recognizable name (e.g., `ApkUp-Updater`).
   * **Expiration:** Select *No expiration* (or 90/365 days if preferred).
   * **Scopes:** For public repositories, **no scopes are required** (leave all checkboxes unchecked). If you want to track your own private repositories, check `repo`.
6. Click **Generate token** at the bottom of the page.
7. **Important:** Copy the generated token string (`ghp_xxxxxxxxxxxxxxxxxxxx`) immediately. GitHub will never display it again.

---

## 3. How to Generate a GitLab Personal Access Token

1. Sign in to your account at **[gitlab.com](https://gitlab.com)** (or your self-hosted GitLab instance).
2. Click your avatar in the left sidebar and select **Edit profile**.
3. In the left navigation, select **Access Tokens**.
4. Click **Add new token**:
   * **Token name:** `ApkUp-Updater`
   * **Expiration date:** Choose an expiration date.
   * **Select scopes:** Check **`read_api`** (grants read-only access to repository releases and package assets).
5. Click **Create personal access token** and copy the token (`glpat-xxxxxxxxxxxxxxxxxxxx`).

---

## 4. Adding and Testing Tokens in ApkUp

ApkUp includes a built-in token validator with one-tap testing:

1. Open **ApkUp** on your device.
2. Tap the **Settings** tab.
3. Open the **Sources** or **Network & Access Tokens** section.
4. Paste your token into the respective field:
   * **GitHub Token:** Paste your `ghp_...` token.
   * **GitLab Token:** Paste your `glpat_...` token.
5. Tap the **Test Token** (🔑) button right next to the input field:
   * 🟢 **Success:** ApkUp connects to the API and displays your current remaining rate limit (e.g., `5,000 / 5,000 requests remaining`).
   * 🔴 **Failure:** An error message indicates whether the token was mistyped, expired, or lacked the required permissions.
6. Tap **Save**. Your token is now active for all background and manual update checks!

---

## 5. Multi-Level GitLab Subgroups (`group/subgroup/project`)

Starting in **ApkUp v1.40.1+**, the GitLab repository resolver supports arbitrary nested subgroup paths.

When linking an app to a GitLab project, you can now enter:
* Standard project: `developer/app-name`
* Subgroup project: `organization/category/app-name`
* Multi-level hierarchy: `enterprise/division/team/mobile/app-name`

ApkUp automatically URL-encodes nested subgroup slugs (`enterprise%2Fdivision%2Fteam%2Fmobile%2Fapp-name`) when querying GitLab REST API v4 endpoints, ensuring releases are fetched accurately without manual configuration.

---

## 6. Privacy & Security FAQ

### Where are my tokens stored?
Your tokens are stored exclusively on your device in Android's private, sandbox-isolated application storage (via encrypted shared preferences).

### Does ApkUp transmit my tokens to any third-party server?
**Never.** ApkUp communicates directly with `api.github.com` and `gitlab.com` via HTTPS. There are no intermediate telemetry, analytics, or proxy servers.

### Can a token be revoked?
Yes, at any time. Simply visit your GitHub or GitLab token management settings and click **Revoke** or **Delete**.
