# App-Verwaltung, Filter, Hintergrund-Prüfung & Backup/Restore in ApkUp

Dieses Dokument erklärt, wie du einzelne fehlerhafte Updates überspringst, Apps dauerhaft von Updates ausschließt, automatische Hintergrund-Prüfungen einstellst und deine gesamte Konfiguration sicherst.

---

## 📑 Inhaltsverzeichnis
1. [🟢 Teil 1: Für alle verständlich erklärt (Leichte Sprache)](#-teil-1-für-alle-verständlich-erklärt-leichte-sprache)
   - [1.1 Der Unterschied: „Version überspringen“ vs. „App dauerhaft ignorieren“](#11-der-unterschied-version-überspringen-vs-app-dauerhaft-ignorieren)
   - [1.2 Wie mache ich eine übersprungene Version oder ignorierte App wieder rückgängig?](#12-wie-mache-ich-eine-übersprungene-version-oder-ignorierte-app-wieder-rückgängig)
   - [1.3 System-Apps ein- oder ausblenden](#13-system-apps-ein--oder-ausblenden)
   - [1.4 Automatische Update-Suche im Hintergrund & Benachrichtigungen](#14-automatische-update-suche-im-hintergrund--benachrichtigungen)
   - [1.5 Anleitung: Einstellungen sichern (Backup) und auf einem neuen Handy wiederherstellen](#15-anleitung-einstellungen-sichern-backup-und-auf-einem-neuen-handy-wiederherstellen)
2. [💻 Teil 2: Technische Dokumentation für Experten & Profis](#-teil-2-technische-dokumentation-für-experten--profis)
   - [2.1 Filter-Architektur: Paketweiter Ausschluss vs. Versions-Pinning](#21-filter-architektur-paketweiter-ausschluss-vs-versions-pinning)
   - [2.2 Energiesparende Hintergrund-Planung via Android `WorkManager`](#22-energiesparende-hintergrund-planung-via-android-workmanager)
   - [2.3 Persistenter Update-Snapshot-Cache für verzögerungsfreien App-Start](#23-persistenter-update-snapshot-cache-für-verzögerungsfreien-app-start)
   - [2.4 Aufbau & Datenschutz der JSON-Sicherungsdatei (Storage Access Framework)](#24-aufbau--datenschutz-der-json-sicherungsdatei-storage-access-framework)
3. [❓ Teil 3: Ausführliche Häufige Fragen (FAQ) & Typische Fehlerbilder](#-teil-3-ausführliche-häufige-fragen-faq--typische-fehlerbilder)
   - [3.1 Wann sollte ich „Diese Version überspringen“ nutzen?](#31-wann-sollte-ich-diese-version-überspringen-nutzen)
   - [3.2 Wann sollte ich „App dauerhaft ignorieren“ nutzen?](#32-wann-sollte-ich-app-dauerhaft-ignorieren-nutzen)
   - [3.3 Warum sollte man bei vorinstallierten System-Apps vorsichtig sein?](#33-warum-sollte-man-bei-vorinstallierten-system-apps-vorsichtig-sein)
   - [3.4 Verbraucht die Hintergrund-Prüfung viel Akku?](#34-verbraucht-die-hintergrund-prüfung-viel-akku)
   - [3.5 Sind in der exportierten Backup-Datei meine installierten APKs enthalten?](#35-sind-in-der-exportierten-backup-datei-meine-installierten-apks-enthalten)
   - [3.6 Kann ich die Backup-Datei auch mit einem Texteditor öffnen und bearbeiten?](#36-kann-ich-die-backup-datei-auch-mit-einem-texteditor-öffnen-und-bearbeiten)
   - [3.7 Typischer Fehler: Warum erhalte ich keine Hintergrund-Benachrichtigungen über neue Updates?](#37-typischer-fehler-warum-erhalte-ich-keine-hintergrund-benachrichtigungen-über-neue-updates)
   - [3.8 Typischer Fehler: „Fehler beim Importieren der Backup-Datei“ nach eigener Bearbeitung](#38-typischer-fehler-fehler-beim-importieren-der-backup-datei-nach-eigener-bearbeitung)
   - [3.9 Typischer Fehler: Warum taucht eine App trotz „Diese Version überspringen“ wieder auf?](#39-typischer-fehler-warum-taucht-eine-app-trotz-diese-version-überspringen-wieder-auf)
4. [🔗 Teil 4: Offizielle Links & Weiterführende Hilfe](#-teil-4-offizielle-links--weiterführende-hilfe)

---

<a name="-teil-1-für-alle-verständlich-erklärt-leichte-sprache"></a>
## 🟢 Teil 1: Für alle verständlich erklärt (Leichte Sprache)

<a name="11-der-unterschied-version-überspringen-vs-app-dauerhaft-ignorieren"></a>
### 1.1 Der Unterschied: „Version überspringen“ vs. „App dauerhaft ignorieren“
Manchmal möchtest du ein bestimmtes Update nicht installieren. Wenn du im Reiter **Updates** auf eine App-Karte tippst, bietet dir ApkUp zwei clevere Möglichkeiten:

| Funktion | Was passiert? | Wann wirst du wieder benachrichtigt? |
| :--- | :--- | :--- |
| **⏭️ Diese Version überspringen** | Nur genau **dieses eine Update** (z. B. Version `2.4.1`) wird ausgeblendet. | Sobald der Entwickler die **nächste neuere Version** (z. B. `2.4.2` oder `2.5.0`) veröffentlicht, zeigt ApkUp die App automatisch wieder an! |
| **🙈 App dauerhaft ignorieren** | Die gesamte App wird von allen zukünftigen Update-Suchen ausgeschlossen. | Nie wieder – bis du die App selbst wieder aus der Ignorier-Liste entfernst. |

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="12-wie-mache-ich-eine-übersprungene-version-oder-ignorierte-app-wieder-rückgängig"></a>
### 1.2 Wie mache ich eine übersprungene Version oder ignorierte App wieder rückgängig?
Du hast jederzeit die volle Kontrolle und kannst beides mit einem Fingertipp rückgängig machen:
- **Über die Einstellungen:** Gehe in die **Einstellungen ➔ App-Verwaltung**. Dort findest du zwei übersichtliche Listen:
  - *„Ignorierte Apps verwalten“*
  - *„Übersprungene Versionen verwalten“*
- **Über den Reiter „Apps“:** Tippe oben in der Filterleiste auf den Chip **„Ignoriert“**. Dort siehst du sofort alle ausgeblendeten Apps und kannst sie direkt wieder einschalten.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="13-system-apps-ein--oder-ausblenden"></a>
### 1.3 System-Apps ein- oder ausblenden
Auf jedem Smartphone sind dutzende System-Programme des Herstellers (Samsung, Xiaomi, Google Pixel) fest vorinstalliert.
- Standardmäßig blendet ApkUp diese System-Apps aus, damit deine Update-Liste sauber und übersichtlich bleibt.
- Wenn du auch System-Komponenten (wie *Android System WebView* oder Hersteller-Apps) aktualisieren möchtest, kannst du in den **Einstellungen ➔ Allgemein ➔ System-Apps einschließen** aktivieren.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="14-automatische-update-suche-im-hintergrund--benachrichtigungen"></a>
### 1.4 Automatische Update-Suche im Hintergrund & Benachrichtigungen
Du musst ApkUp nicht jeden Tag von Hand öffnen, um nach neuen Versionen zu suchen:
- In den **Einstellungen ➔ Hintergrund-Updates** kannst du festlegen, wie oft ApkUp automatisch im Hintergrund nach Updates suchen soll:
  - Alle **6 Stunden**
  - Alle **12 Stunden**
  - Einmal täglich (**24 Stunden** – Empfohlen)
  - Alle **2 Tage (48 Stunden)**
  - Einmal pro Woche (**7 Tage**)
- Sobald neue Updates gefunden werden, schickt dir ApkUp eine dezente Benachrichtigung aufs Smartphone.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="15-anleitung-einstellungen-sichern-backup-und-auf-einem-neuen-handy-wiederherstellen"></a>
### 1.5 Anleitung: Einstellungen sichern (Backup) und auf einem neuen Handy wiederherstellen
Wenn du dir ein neues Smartphone kaufst oder die App neu installierst, musst du deine Einstellungen, ignorierten Apps und verknüpften GitHub-Projekte nicht neu einrichten:

- **📤 Backup erstellen (Exportieren):**
  1. Öffne **ApkUp ➔ Einstellungen ➔ Sicherung & Wiederherstellung**.
  2. Tippe auf **„Konfiguration exportieren“**.
  3. Wähle einen Speicherort (z. B. deinen Download-Ordner oder Google Drive) und speichere die Datei (z. B. `apkup-backup.json`).
- **📥 Backup einspielen (Importieren):**
  1. Öffne **ApkUp** auf deinem neuen Gerät **➔ Einstellungen ➔ Sicherung & Wiederherstellung**.
  2. Tippe auf **„Konfiguration importieren“**.
  3. Wähle deine gespeicherte Datei `apkup-backup.json` aus. Alle deine Quellen, Filter, ignorierten Apps und GitHub-Verknüpfungen sind sofort wieder da!

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="-teil-2-technische-dokumentation-für-experten--profis"></a>
## 💻 Teil 2: Technische Dokumentation für Experten & Profis

<a name="21-filter-architektur-paketweiter-ausschluss-vs-versions-pinning"></a>
### 2.1 Filter-Architektur: Paketweiter Ausschluss vs. Versions-Pinning
ApkUp trennt paketweite Ausschlüsse und versionsspezifische Ausschlüsse auf Architekturebene strikt voneinander:

1. **Paketweiter Ausschluss (App ignorieren):**
   Wird bereits **vor** den Netzwerkabfragen angewendet. Ignorierte Paketnamen (`applicationId`) werden gar nicht erst in die Batch-Anfragen an externe APIs aufgenommen. Das reduziert die Netzwerklast, schont Ratenlimits (wie das GitHub-API-Kontingent) und erhöht den Datenschutz.
2. **Versionsspezifisches Pinning (Version überspringen):**
   Speichert die Kombination aus Paketname, übersprungener Versions-Zeichenkette und der internen Android-Build-Nummer (`versionCode`). Solange die Update-Quellen denselben `versionCode` melden, wird der Eintrag herausgefiltert. Sobald eine Quelle einen strikt höheren `versionCode` ausliefert, erlischt die Sperre automatisch und das neuere Release wird regulär angezeigt.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="22-energiesparende-hintergrund-planung-via-android-workmanager"></a>
### 2.2 Energiesparende Hintergrund-Planung via Android `WorkManager`
Für periodische Update-Prüfungen nutzt ApkUp keinen dauerhaft laufenden Hintergrunddienst, sondern übergibt die Zeitplanung an den systemeigenen **Android `WorkManager`** (`JobScheduler`):
- **Netzwerk-Bedingung (`NetworkType.CONNECTED`):** Der Job wird vom Betriebssystem nur dann ausgelöst, wenn eine aktive Datenverbindung besteht.
- **Doze-Mode & App-Standby:** Android bündelt die Ausführung mit anderen System-Wartungsfenstern, sodass das Modem nicht separat aufgeweckt werden muss.
- **Dynamische Neuplanung:** Bei einer Änderung des Prüfintervalls in den Einstellungen wird der bestehende periodische Job nahtlos aktualisiert.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="23-persistenter-update-snapshot-cache-für-verzögerungsfreien-app-start"></a>
### 2.3 Persistenter Update-Snapshot-Cache für verzögerungsfreien App-Start
Damit die App beim Öffnen sofort und ohne erneute Netzwerkwartezeit die zuletzt gefundenen Updates anzeigen kann, speichert ApkUp nach jeder erfolgreichen Suche einen lokalen **Update-Snapshot** im geschützten App-Speicher:
- Der Snapshot enthält alle gefundenen Updates inklusive ihrer alternativen Quellen und Versionsdaten.
- Beim Starten von ApkUp wird dieser Snapshot sofort geladen und gleichzeitig mit dem aktuellen Stand des Android `PackageManager` abgeglichen: Wurde eine App in der Zwischenzeit bereits manuell oder über den Play Store aktualisiert, entfernt ApkUp das erledigte Update sofort automatisch aus der Anzeige.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="24-aufbau--datenschutz-der-json-sicherungsdatei-storage-access-framework"></a>
### 2.4 Aufbau & Datenschutz der JSON-Sicherungsdatei (Storage Access Framework)
Für den Export und Import der Einstellungen nutzt ApkUp das offizielle **Android Storage Access Framework (SAF)**. Dadurch benötigt ApkUp keinerlei weitreichende Dateisystem-Berechtigungen (`READ_EXTERNAL_STORAGE` oder `MANAGE_EXTERNAL_STORAGE`) – die App erhält nur genau auf die vom Nutzer ausgewählte `.json`-Datei Lese- bzw. Schreibzugriff.

In der exportierten JSON-Datei werden gespeichert:
- Aktivierte Update-Quellen und Filter-Einstellungen (Alpha/Beta-Filter, System-Apps, Architektur-Filter)
- Liste der dauerhaft ignorierten Paketnamen
- Liste der übersprungenen Einzelversionen
- Manuell verknüpfte GitHub- und GitLab-Repositories
- Design-, Anzeige- und Hintergrund-Prüfungs-Optionen

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="-teil-3-ausführliche-häufige-fragen-faq--typische-fehlerbilder"></a>
## ❓ Teil 3: Ausführliche Häufige Fragen (FAQ) & Typische Fehlerbilder

<a name="31-wann-sollte-ich-diese-version-überspringen-nutzen"></a>
### 3.1 Wann sollte ich „Diese Version überspringen“ nutzen?
Diese Funktion ist ideal, wenn du weißt, dass genau ein bestimmtes Update einer App einen Fehler hat (z. B. weil andere Nutzer berichten, dass Version `4.1.0` abstürzt). Du überspringst einfach `4.1.0` und wirst von ApkUp automatisch wieder erinnert, sobald die reparierte Version `4.1.1` erscheint.

---

<a name="32-wann-sollte-ich-app-dauerhaft-ignorieren-nutzen"></a>
### 3.2 Wann sollte ich „App dauerhaft ignorieren“ nutzen?
Das ist besonders nützlich, wenn du eine App bewusst auf einer bestimmten alten Version behalten möchtest (z. B. eine speziell angepasste App, eine Mod-Version oder eine App, bei der dir das neue Design nicht gefällt).

---

<a name="33-warum-sollte-man-bei-vorinstallierten-system-apps-vorsichtig-sein"></a>
### 3.3 Warum sollte man bei vorinstallierten System-Apps vorsichtig sein?
Viele Hersteller (wie Samsung, Xiaomi oder Oppo) passen ihre eigenen System-Apps (z. B. Telefon-App, Kamera, Galerie, Launcher) speziell an das jeweilige Smartphone-Modell und die Android-Version an.
- Wenn man über APKMirror eine System-App installiert, die eigentlich für ein anderes Smartphone-Modell gedacht war, kann diese System-App abstürzen.
- Deshalb blendet ApkUp System-Apps standardmäßig aus. Schalte die Option nur ein, wenn du genau weißt, welche System-Komponente du aktualisieren möchtest.

---

<a name="34-verbraucht-die-hintergrund-prüfung-viel-akku"></a>
### 3.4 Verbraucht die Hintergrund-Prüfung viel Akku?
**Nein.** ApkUp hält keinen dauerhaften Prozess für die Update-Suche offen, sondern übergibt die Planung an das Android-Betriebssystem (`WorkManager`). Android führt die kurze Prüfung (dauert meist nur 3–5 Sekunden) genau dann aus, wenn dein Smartphone ohnehin gerade wach ist und eine aktive WLAN- oder Mobilfunkverbindung hat.

---

<a name="35-sind-in-der-exportierten-backup-datei-meine-installierten-apks-enthalten"></a>
### 3.5 Sind in der exportierten Backup-Datei meine installierten APKs enthalten?
Nein, die `.json`-Datei sichert ausschließlich deine **ApkUp-Einstellungen, Filter, ignorierten Apps und Repository-Verknüpfungen**. Deshalb ist die Backup-Datei auch nur wenige Kilobyte klein und lässt sich blitzschnell teilen oder in der Cloud speichern.

---

<a name="36-kann-ich-die-backup-datei-auch-mit-einem-texteditor-öffnen-und-bearbeiten"></a>
### 3.6 Kann ich die Backup-Datei auch mit einem Texteditor öffnen und bearbeiten?
**Ja!** Da es sich um eine sauber formatierte Standard-JSON-Datei handelt, kannst du sie am PC oder Smartphone mit jedem beliebigen Texteditor öffnen, dort z. B. mehrere GitHub-Repositories auf einmal eintragen und die Datei anschließend wieder in ApkUp importieren.

---

<a name="37-typischer-fehler-warum-erhalte-ich-keine-hintergrund-benachrichtigungen-über-neue-updates"></a>
### 3.7 Typischer Fehler: Warum erhalte ich keine Hintergrund-Benachrichtigungen über neue Updates?
Wenn die automatische Hintergrund-Prüfung eingeschaltet ist, du aber trotzdem keine Meldungen erhältst, liegt das fast immer an einer dieser zwei Smartphone-Einstellungen:
1. **Benachrichtigungs-Berechtigung ab Android 13 abgelehnt:**
   - Öffne die **Android-Einstellungen ➔ Apps ➔ ApkUp ➔ Benachrichtigungen** und stelle sicher, dass der Hauptschalter **„Alle ApkUp-Benachrichtigungen“** eingeschaltet ist.
2. **Strenge Akku-Optimierung des Smartphone-Herstellers:**
   - Marken wie Samsung, Xiaomi, OnePlus oder Huawei unterdrücken Hintergrund-Aufgaben von Apps, die längere Zeit nicht geöffnet wurden.
   - **Lösung:** Gehe in die **Android-Einstellungen ➔ Apps ➔ ApkUp ➔ Akku** und wähle dort **„Nicht eingeschränkt“** (*Unrestricted*).

---

<a name="38-typischer-fehler-fehler-beim-importieren-der-backup-datei-nach-eigener-bearbeitung"></a>
### 3.8 Typischer Fehler: „Fehler beim Importieren der Backup-Datei“ nach eigener Bearbeitung
Wenn du eine exportierte `.json`-Backup-Datei von Hand in einem Texteditor bearbeitet hast und ApkUp beim Importieren einen Fehler meldet, hat sich meistens ein kleiner Tippfehler in die JSON-Struktur eingeschlichen:
- **Häufigste Ursache:** Ein überflüssiges Komma (`,`) hinter dem allerletzten Eintrag einer Liste oder vergessene Anführungszeichen (`"`).
- **Lösung:** Prüfe deine bearbeitete Datei kurz auf einer kostenlosen Prüfseite wie *jsonlint.com* oder exportiere aus ApkUp eine frische Datei als Vorlage.

---

<a name="39-typischer-fehler-warum-taucht-eine-app-trotz-diese-version-überspringen-wieder-auf"></a>
### 3.9 Typischer Fehler: Warum taucht eine App trotz „Diese Version überspringen“ wieder auf?
Die Funktion **„Diese Version überspringen“** merkt sich exakt die interne Build-Nummer (`versionCode`) des übersprungenen Updates.
- Veröffentlicht der Entwickler wenige Stunden später einen kleinen Hotfix (z. B. mit gleichem Versionsnamen `2.1.0`, aber einer neuen internen Build-Nummer `2101` statt `2100`), erkennt ApkUp das richtigerweise als neues Release und bietet es dir wieder an.
- Wenn du für eine App überhaupt keine Updates mehr sehen möchtest, wähle stattdessen **„App dauerhaft ignorieren“**.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="-teil-4-offizielle-links--weiterführende-hilfe"></a>
## 🔗 Teil 4: Offizielle Links & Weiterführende Hilfe

Hier findest du weiterführende Informationen und offizielle Hilfeseiten rund um Hintergrund-Aufgaben unter Android und das JSON-Backup-Format:

- 🔋 **Don't Kill My App! (Hersteller-Anleitungen gegen Hintergrund-Stopps):** [dontkillmyapp.com](https://dontkillmyapp.com/) *(Schritt-für-Schritt-Anleitungen für Samsung, Xiaomi, Pixel, OnePlus & Co., damit Hintergrund-Prüfungen zuverlässig durchlaufen)*
- ⚙️ **Android Developers – WorkManager Dokumentation:** [developer.android.com/topic/libraries/architecture/workmanager](https://developer.android.com/topic/libraries/architecture/workmanager) *(Technische Dokumentation zur energiesparenden Hintergrund-Planung unter Android)*
- 📋 **JSONLint – Online JSON-Prüfer:** [jsonlint.com](https://jsonlint.com/) *(Praktisches Werkzeug, falls du deine `apkup-backup.json` manuell am PC bearbeiten und auf Tippfehler prüfen möchtest)*

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)
