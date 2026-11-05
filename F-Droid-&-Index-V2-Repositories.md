# 📦 F-Droid & Index V2 Repositories in ApkUp

Starting with **v1.40.0+**, ApkUp upgrades its F-Droid and community repository processing to the modern **F-Droid Index V2** specification (`index-v2.json`). This brings dramatic improvements in network efficiency, memory usage, and update accuracy.

---

## 📑 Quick Navigation

* [1. What is F-Droid Index V2?](#1-what-is-f-droid-index-v2)
* [2. Why the Upgrade from Index V1 (`index.xml`)?](#2-why-the-upgrade-from-index-v1-indexxml)
* [3. Supported Community Repositories (IzzyOnDroid, Official F-Droid)](#3-supported-community-repositories-izzyondroid-official-f-droid)
* [4. Adding Custom F-Droid Repositories](#4-adding-custom-f-droid-repositories)
* [5. Security, Signing Keys & Fingerprint Verification](#5-security-signing-keys--fingerprint-verification)

---

## 1. What is F-Droid Index V2?

The F-Droid Index V2 format is the next-generation metadata catalog for Android open-source repositories. Instead of relying on monolithic, memory-intensive XML archives, Index V2 distributes repository manifests formatted as streamlined JSON objects (`index-v2.json`), partitioned by application packages and cryptographic release signatures.

---

## 2. Why the Upgrade from Index V1 (`index.xml`)?

Prior to v1.40, repository metadata was parsed from legacy `index.jar` / `index.xml` feeds. This came with significant disadvantages on mobile devices:
* ⚠️ **High RAM & CPU Consumption:** Parsing a 30+ MB uncompressed XML file required tens of megabytes of heap allocation and could cause stutter on mid-range devices.
* ⚠️ **Slow Cold Checks:** Reading XML tags sequentially slowed down background checks.
* ⚠️ **Bandwidth Waste:** Entire catalogues had to be parsed even if only a few packages changed.

### The Index V2 Advantages in ApkUp:
* ⚡ **Streaming JSON Parser:** ApkUp streams `index-v2.json` directly from the network without allocating huge string buffers into RAM.
* ⚡ **Differential / Timestamp Caching:** Uses `ETag` and `Last-Modified` HTTP headers to download changes only when the repository was updated upstream.
* ⚡ **Instant Package Matching:** Direct hashmap lookup matching your device's installed package names in milliseconds.

---

## 3. Supported Community Repositories

ApkUp connects natively with major verified repositories:
1. **IzzyOnDroid (`apt.izzysoft.de`):** The premier curated repository for open-source applications built directly from developer repositories with original developer signatures.
2. **Official F-Droid Repository (`f-droid.org`):** The global repository for free and open-source software built from source on F-Droid build servers.
3. **Custom Third-Party Repositories:** Any repository implementing the F-Droid standard.

---

## 4. Adding Custom F-Droid Repositories

To add your own custom repository (or a private team repo):
1. In ApkUp, navigate to **Settings ➔ Sources ➔ Custom Repositories**.
2. Tap **Add Repository** (+).
3. Enter:
   * **Repository URL:** e.g., `https://example.com/fdroid/repo`
   * **Signing Fingerprint (Optional but Recommended):** The SHA-256 fingerprint of the repository signing certificate.
4. Tap **Save**. ApkUp will validate the repository index and begin tracking updates for matching packages.

---

## 5. Security, Signing Keys & Fingerprint Verification

### Repository Verification
When fetching `entry.json` or `index-v2.json`, ApkUp validates the repository manifest against the provider's official signing key. Tampered or corrupted index files are rejected immediately.

### Package Signature Isolation
F-Droid builds packages with its own official signing keys, while developers signing their own releases (or packages from IzzyOnDroid / GitHub) use developer private keys. ApkUp enforces **cryptographic signature matching** before recommending or installing any update to ensure that Android does not reject the package with an `INSTALL_FAILED_UPDATE_INCOMPATIBLE` error.
