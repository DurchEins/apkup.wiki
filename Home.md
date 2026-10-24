# 📖 Willkommen im offiziellen ApkUp Wiki

Willkommen in der zentralen Wissensdatenbank und Dokumentation von **ApkUp**!  
Jeder Leitfaden in diesem Wiki ist **zweistufig aufgebaut**:
- 🟢 **Teil 1 (Für alle verständlich erklärt):** Schritt-für-Schritt-Anleitungen in einfacher, klarer Alltagssprache ohne Fachchinesisch.
- 💻 **Teil 2 (Technische Dokumentation für Experten & Profis):** Tiefgehende Erklärungen zu Architektur, Sicherheitsmechanismen, Kryptografie und Android-System-Schnittstellen.
- ❓ **Teil 3 & 4 (Ausführliche FAQs, Fehlerbehebung & Offizielle Links):** Lösungen für typische Stolpersteine aus der Praxis sowie weiterführende Hilfe.

---

## 📚 Verfügbare Handbücher & Leitfäden

### 1. [⚡ Shizuku & Stille Hintergrund-Installationen](https://github.com/DurchEins/apkup/wiki/Shizuku-&-Hintergrund-Installation)
- **Für Einsteiger:** Was ist Shizuku, warum erspart es dir das Bestätigen jedes einzelnen Updates und wie richtest du es in 2 Minuten komplett ohne Root und ohne PC ein?
- **Für Experten:** Dual-Path-Installations-Pipeline, Binder-IPC, `pm install-create -r -i com.android.vending` (Play-Store-Attribution) und Android 14+ Background Activity Launch (BAL) Resilienz.
- **Praxis-Hilfe:** Lösungen für Xiaomi/HyperOS, Samsung und OnePlus, wenn das Drahtlose Debugging hängt oder Shizuku im Hintergrund beendet wird.

---

### 2. [🌐 Update-Quellen, Repository-Verknüpfung & Signaturschutz](https://github.com/DurchEins/apkup/wiki/Update-Quellen,-Repository-Verknüpfung-&-Signaturschutz)
- **Für Einsteiger:** Überblick über alle 5 Quellen (*Google Play Store, APKMirror, IzzyOnDroid, GitHub, GitLab*), der direkte In-App-Download von APKMirror, wie die digitale App-Signatur dich vor gefälschten Updates schützt und wie du eigene GitHub-/GitLab-Projekte verknüpfst.
- **Für Experten:** Parallele Multi-Source-Aggregation, kryptografische SHA-1/SHA-256-Zertifikatsprüfung, gehärtete `.apkm`-Split-Entpackung (Zip-Slip-Schutz) und automatische HTTP-429-Sitzungsrotation für den Google Play Store.
- **Praxis-Hilfe:** Was tun bei `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, APKMirror `404 Not Found` oder GitHub Rate-Limits?

---

### 3. [🛠️ App-Verwaltung, Filter, Hintergrund-Prüfung & Backup/Restore](https://github.com/DurchEins/apkup/wiki/App-Verwaltung,-Filter,-Hintergrund-Prüfung-&-Backup)
- **Für Einsteiger:** Der Unterschied zwischen *„Diese Version überspringen“* und *„App dauerhaft ignorieren“*, Umgang mit vorinstallierten System-Apps, automatische Update-Suche im Hintergrund und wie du deine Einstellungen auf ein neues Smartphone überträgst.
- **Für Experten:** Paketweiter Ausschluss vs. `versionCode`-Pinning, energiesparende Job-Planung via Android `WorkManager`, persistenter Update-Snapshot-Cache und das JSON-Sicherungsformat über das Android Storage Access Framework (SAF).
- **Praxis-Hilfe:** Warum kommen keine Hintergrund-Benachrichtigungen an (Android 13+ Berechtigung & Hersteller-Akku-Optimierung) und wie bearbeitet man die `.json`-Backup-Datei fehlerfrei im Texteditor?

---

## 🔗 Schnelleinstieg & Projekt-Links
- 🏠 **[Zurück zur ApkUp Projekt-Startseite (README)](https://github.com/DurchEins/apkup)**
- 📦 **[Neueste ApkUp Version herunterladen (GitHub Releases)](https://github.com/DurchEins/apkup/releases)**
- 🐛 **[Fehler melden oder Idee vorschlagen (GitHub Issues)](https://github.com/DurchEins/apkup/issues)**
- 🛡️ **[Sicherheitsrichtlinie (SECURITY.md)](https://github.com/DurchEins/apkup/blob/main/SECURITY.md)**
