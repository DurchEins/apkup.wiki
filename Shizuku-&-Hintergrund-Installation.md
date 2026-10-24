# Shizuku & Stille Hintergrund-Installationen in ApkUp

Dieses Dokument erklärt die Einrichtung und technische Funktionsweise von **Shizuku** sowie des Hintergrund-Installationsdienstes in ApkUp – im ersten Teil leicht verständlich für den Alltag und im zweiten Teil als technische Referenz für Fortgeschrittene und Entwickler.

---

## 📑 Inhaltsverzeichnis
1. [🟢 Teil 1: Für alle verständlich erklärt (Leichte Sprache)](#-teil-1-für-alle-verständlich-erklärt-leichte-sprache)
   - [1.1 Warum fragt Android normalerweise bei jedem Update nach?](#11-warum-fragt-android-normalerweise-bei-jedem-update-nach)
   - [1.2 Was ist Shizuku und welchen Vorteil bringt es mir?](#12-was-ist-shizuku-und-welchen-vorteil-bringt-es-mir)
   - [1.3 Schritt-für-Schritt-Anleitung: Shizuku ohne Root einrichten](#13-schritt-für-schritt-anleitung-shizuku-ohne-root-einrichten)
   - [1.4 Shizuku in ApkUp aktivieren (Der 3-Punkte-Status)](#14-shizuku-in-apkup-aktivieren-der-3-punkte-status)
   - [1.5 Was passiert, wenn mein Bildschirm ausgeht oder ich die App verlasse?](#15-was-passiert-wenn-mein-bildschirm-ausgeht-oder-ich-die-app-verlasse)
2. [💻 Teil 2: Technische Dokumentation für Experten & Profis](#-teil-2-technische-dokumentation-für-experten--profis)
   - [2.1 Architektur der zweistufigen Installations-Pipeline](#21-architektur-der-zweistufigen-installations-pipeline)
   - [2.2 IPC-Kommunikation über Android Binder](#22-ipc-kommunikation-über-android-binder)
   - [2.3 PackageManager Shell-Pipeline & Play-Store-Attribution (`com.android.vending`)](#23-packagemanager-shell-pipeline--play-store-attribution-comandroidvending)
   - [2.4 Vordergrund-Dienst (Foreground Service) & Android 14+ BAL-Resilienz](#24-vordergrund-dienst-foreground-service--android-14-bal-resilienz)
3. [❓ Teil 3: Ausführliche Häufige Fragen (FAQ) & Typische Fehlerbilder](#-teil-3-ausführliche-häufige-fragen-faq--typische-fehlerbilder)
   - [3.1 Brauche ich für Shizuku Root-Rechte auf meinem Smartphone?](#31-brauche-ich-für-shizuku-root-rechte-auf-meinem-smartphone)
   - [3.2 Verliere ich durch Shizuku meine Herstellergarantie oder funktionieren Banking-Apps nicht mehr?](#32-verliere-ich-durch-shizuku-meine-herstellergarantie-oder-funktionieren-banking-apps-nicht-mehr)
   - [3.3 Warum muss ich Shizuku nach einem kompletten Neustart des Handys neu starten?](#33-warum-muss-ich-shizuku-nach-einem-kompletten-neustart-des-handys-neu-starten)
   - [3.4 Fehler: „Drahtloses Debugging“ ist ausgegraut und lässt sich nicht einschalten!](#34-fehler-drahtloses-debugging-ist-ausgegraut-und-lässt-sich-nicht-einschalten)
   - [3.5 Fehler: Shizuku sucht endlos nach dem Kopplungsdienst oder die Code-Eingabe erscheint nicht!](#35-fehler-shizuku-sucht-endlos-nach-dem-kopplungsdienst-oder-die-code-eingabe-erscheint-nicht)
   - [3.6 Fehler: Shizuku beendet sich nach einiger Zeit von selbst im Hintergrund (Xiaomi, Samsung, OnePlus)!](#36-fehler-shizuku-beendet-sich-nach-einiger-zeit-von-selbst-im-hintergrund-xiaomi-samsung-oneplus)
   - [3.7 Was passiert, wenn Shizuku plötzlich beendet wird, während ApkUp ein Update lädt?](#37-was-passiert-wenn-shizuku-plötzlich-beendet-wird-während-apkup-ein-update-lädt)
   - [3.8 Funktioniert „Alle aktualisieren“ (Update All) auch ohne Shizuku?](#38-funktioniert-alle-aktualisieren-update-all-auch-ohne-shizuku)
   - [3.9 Warum erkennt mein Smartphone mit Shizuku installierte Apps als „Vom Google Play Store installiert“?](#39-warum-erkennt-mein-smartphone-mit-shizuku-installierte-apps-als-vom-google-play-store-installiert)
4. [🔗 Teil 4: Offizielle Links & Weiterführende Hilfe](#-teil-4-offizielle-links--weiterführende-hilfe)

---

<a name="-teil-1-für-alle-verständlich-erklärt-leichte-sprache"></a>
## 🟢 Teil 1: Für alle verständlich erklärt (Leichte Sprache)

<a name="11-warum-fragt-android-normalerweise-bei-jedem-update-nach"></a>
### 1.1 Warum fragt Android normalerweise bei jedem Update nach?
Aus Sicherheitsgründen erlaubt Android normalen Apps nicht, andere Programme einfach von selbst im Hintergrund zu installieren. Wenn du in einer App ohne Zusatzberechtigung 10 Updates startest, blendet Android **10 Mal nacheinander** ein kleines Bestätigungsfenster ein (*„Möchtest du diese App aktualisieren? [Abbrechen] [Aktualisieren]“*). Du musst jedes einzelne Fenster von Hand antippen.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="12-was-ist-shizuku-und-welchen-vorteil-bringt-es-mir"></a>
### 1.2 Was ist Shizuku und welchen Vorteil bringt es mir?
**[Shizuku](https://shizuku.rikka.app/)** ist eine kostenlose, quelloffene Hilfs-App für Android. Sie nutzt eine offizielle Systemfunktion von Android (das sogenannte *Drahtlose Debugging*), um vertrauenswürdigen Apps wie **ApkUp** genau die Berechtigung zu geben, die sonst nur der vorinstallierte Google Play Store besitzt.

**Dein Vorteil mit Shizuku in ApkUp:**
- ⚡ **Ein Klick auf „Alle aktualisieren“ reicht:** Alle verfügbaren Updates werden heruntergeladen und **vollautomatisch im Hintergrund installiert**, ohne dass du auch nur ein einziges Bestätigungsfenster antippen musst!
- 🛡️ **Kein Root nötig:** Dein Smartphone bleibt im Originalzustand.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="13-schritt-für-schritt-anleitung-shizuku-ohne-root-einrichten"></a>
### 1.3 Schritt-für-Schritt-Anleitung: Shizuku ohne Root einrichten
Ab Android 11 kannst du Shizuku direkt auf deinem Smartphone ohne PC einrichten (siehe auch das [offizielle Shizuku-Benutzerhandbuch](https://shizuku.rikka.app/guide/setup/)):

1. **Schritt 1 – Shizuku herunterladen:**  
   Installiere die offizielle App **Shizuku** kostenlos aus dem [Google Play Store](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api) oder über [GitHub](https://github.com/RikkaApps/Shizuku/releases).
2. **Schritt 2 – Entwickleroptionen freischalten:**  
   Öffne die **Android-Einstellungen ➔ Über das Telefon**. Tippe **7-mal schnell hintereinander** ganz unten auf die **„Build-Nummer“**, bis die Meldung erscheint: *„Du bist jetzt Entwickler!“*.
3. **Schritt 3 – Drahtloses Debugging koppeln (einmalig):**  
   - Verbinde dein Smartphone mit einem WLAN.
   - Öffne die **Shizuku-App** und tippe unter *„Starten über Kabelloses Debugging“* auf **„Kopplung“** (*Pairing*).
   - Tippe auf den Button **„Entwickleroptionen“**.
   - Scrolle zu **„Drahtloses Debugging“**, schalte es ein und tippe direkt auf den Text *„Drahtloses Debugging“*, um das Untermenü zu öffnen.
   - Wähle **„Gerät mit Kopplungscode koppeln“** und gib den angezeigten 6-stelligen Zahlencode oben in die Benachrichtigung von Shizuku ein.
4. **Schritt 4 – Shizuku starten:**  
   Gehe zurück in die Shizuku-App und tippe auf **„Starten“**. Nach 2–3 Sekunden steht oben in Shizuku: *„Shizuku läuft“*. *(Danach kannst du das WLAN auch wieder ausschalten – Shizuku läuft trotzdem weiter!)*

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="14-shizuku-in-apkup-aktivieren-der-3-punkte-status"></a>
### 1.4 Shizuku in ApkUp aktivieren (Der 3-Punkte-Status)
Öffne **ApkUp** und wechsle in den Reiter **Einstellungen ➔ Installation**. Dort siehst du eine übersichtliche Status-Anzeige mit drei Prüfpunkten:

| Status-Punkt | Bedeutung | Was tun, wenn nicht aktiv? |
| :--- | :--- | :--- |
| **1. Shizuku installiert** | Prüft, ob die Shizuku-App auf dem Handy vorhanden ist. | Shizuku aus dem [Google Play Store](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api) installieren. |
| **2. Dienst läuft (Binder)** | Prüft, ob Shizuku im Hintergrund gestartet wurde. | Shizuku-App öffnen und auf *„Starten“* tippen. |
| **3. Berechtigung erteilt** | Prüft, ob ApkUp auf Shizuku zugreifen darf. | Schalter in ApkUp umlegen und im Pop-up auf *„Immer erlauben“* tippen. |

Sobald alle drei Punkte grün leuchten, laufen sämtliche Installationen in ApkUp komplett geräuschlos und automatisch ab!

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="15-was-passiert-wenn-mein-bildschirm-ausgeht-oder-ich-die-app-verlasse"></a>
### 1.5 Was passiert, wenn mein Bildschirm ausgeht oder ich die App verlasse?
Seit Version **v1.32** besitzt ApkUp einen eigenen Hintergrund-Dienst (*Foreground Download Service*):
- Wenn du ein großes Update oder *„Alle aktualisieren“* startest, kannst du ApkUp sofort minimieren, andere Apps nutzen oder das Display ausschalten.
- Oben in deiner Benachrichtigungsleiste siehst du jederzeit, welche App gerade geladen wird, inklusive Prozent-Ladebalken und einem **„Abbrechen“**-Button.
- **Mit Shizuku:** Die Apps werden selbst bei ausgeschaltetem Bildschirm fertig installiert.
- **Ohne Shizuku:** Sobald der Download im Hintergrund fertig ist, schickt dir ApkUp eine Benachrichtigung (*„Bereit zur Installation“*), auf die du nur einmal kurz tippen musst.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="-teil-2-technische-dokumentation-für-experten--profis"></a>
## 💻 Teil 2: Technische Dokumentation für Experten & Profis

<a name="21-architektur-der-zweistufigen-installations-pipeline"></a>
### 2.1 Architektur der zweistufigen Installations-Pipeline
Um maximale Zuverlässigkeit bei Einzel- und Sammel-Updates zu gewährleisten, nutzt ApkUp eine **Dual-Path-Strategie mit automatischem Fallback**. Alle Installationsaufträge werden über eine synchronisierte Warteschlange (Mutex-Lock) sequenziell abgearbeitet:

```mermaid
flowchart TD
    Start["Installations-Auftrag (Single APK / Split-Bundle)"] --> Mutex["Sequenzielle Session-Synchronisation"]
    Mutex --> CheckPref{"Shizuku-Modus aktiv?"}
    
    CheckPref -- "Ja" --> CheckBinder{"Shizuku-Binder & Berechtigung bereit?"}
    CheckPref -- "Nein" --> NativePath["Standard Android PackageInstaller API"]
    
    CheckBinder -- "Bereit" --> ShizukuExec["Privilegierte PackageManager Shell-Transaktion"]
    CheckBinder -- "Nicht bereit / Abgelehnt" --> FallbackNotice["Hinweis + Automatischer Fallback"]
    
    ShizukuExec --> ShizukuSuccess{"Exit Code == 0 & 'Success'?"}
    ShizukuSuccess -- "Ja" --> Cleanup["Temporäre Dateien bereinigen & Erfolg melden"]
    ShizukuSuccess -- "Nein (Fehler)" --> FallbackNotice
    
    FallbackNotice --> NativePath
    NativePath --> BALCheck{"App im Vordergrund?"}
    BALCheck -- "Ja" --> DirectDialog["System-Installationsdialog sofort öffnen"]
    BALCheck -- "Nein (Hintergrund / Sperrbildschirm)" --> HeadsUpNotif["Priorisierte Installations-Benachrichtigung senden"]
    DirectDialog --> Cleanup
    HeadsUpNotif --> Cleanup
```

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="22-ipc-kommunikation-über-android-binder"></a>
### 2.2 IPC-Kommunikation über Android Binder
Die Kommunikation mit dem privilegierten Shizuku-Server (der unter der System-Kennung `UID 2000 / shell` oder `UID 0 / root` läuft) erfolgt über Androids Inter-Process Communication (Binder IPC):
- **Paket-Verifikation:** Abfrage über den Android `PackageManager`, ob das Paket `moe.shizuku.privileged.api` auf dem Gerät registriert ist.
- **Liveness-Check:** Synchrone Prüfung des Remote-Binder-Deskriptors vor jeder Transaktion.
- **Reaktive Status-Ereignisse:** Über System-Listener für Binder-Empfang, Binder-Abbruch und Berechtigungsänderungen aktualisiert sich die Oberfläche in Echtzeit, sobald der Shizuku-Dienst im Hintergrund gestartet oder gestoppt wird.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="23-packagemanager-shell-pipeline--play-store-attribution-comandroidvending"></a>
### 2.3 PackageManager Shell-Pipeline & Play-Store-Attribution (`com.android.vending`)
Bei einer Installation über Shizuku führt ApkUp eine mehrstufige Transaktion gegen den Android-System-Paketmanager (`pm`) aus:

1. **Isoliertes Staging & GZIP-Prüfung:**
   Alle heruntergeladenen Paket-Teile (Einzel-APK, entpackte `.apkm`-Splits oder komprimierte Google-Play-Splits) werden im privaten App-Cache vorbereitet und bei Bedarf automatisch anhand ihrer GZIP-Header (`0x1f8b`) dekomprimiert.
2. **Session-Erstellung mit Play-Store-Ursprung:**
   ```bash
   pm install-create -r -i com.android.vending
   ```
   - `-r`: Ersetzt die bestehende App unter vollständiger Beibehaltung aller Nutzerdaten (`INSTALL_REPLACE_EXISTING`).
   - `-i com.android.vending`: Setzt den offiziellen Installations-Ursprung (`installerPackageName`) auf den Google Play Store. Dadurch funktionieren auch Apps problemlos, die zur Laufzeit prüfen, ob sie aus einer offiziellen Store-Quelle installiert wurden.
3. **Streaming der Paketdaten über Standard-Input (`stdin`):**
   Für jede APK-Teildatei werden die Binärdaten direkt über einen Dateideskriptor-Stream an den `pm`-Prozess übergeben:
   ```bash
   pm install-write -S <byte_size> <session_id> <split_name.apk> -
   ```
   Durch das direkte Piping über `stdin` werden SELinux-Zugriffsbeschränkungen auf private App-Verzeichnisse sauber vermieden.
4. **Atomarer Commit & Rollback-Schutz:**
   ```bash
   pm install-commit <session_id>
   ```
   Schlägt ein Teilschritt fehl, wird die Sitzung über `pm install-abandon <session_id>` sauber verworfen und der temporäre Cache restlos bereinigt.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="24-vordergrund-dienst-foreground-service--android-14-bal-resilienz"></a>
### 2.4 Vordergrund-Dienst (Foreground Service) & Android 14+ BAL-Resilienz
Um zu verhindern, dass das Android-Betriebssystem laufende Downloads bei ausgeschaltetem Display oder hoher Speicherauslastung abbricht, führt ApkUp aktive Transfers in einem geschützten **Android Foreground Service** (`foregroundServiceType="dataSync"`) aus:
- **Lebenszyklus-Steuerung:** Der Dienst bleibt genau so lange aktiv, bis alle laufenden Downloads und Installationen in der Warteschlange abgeschlossen sind, und beendet sich danach sofort von selbst.
- **Schutz vor Background Activity Launch (BAL) Blockaden ab Android 10–15:**
  Wenn Shizuku **nicht** genutzt wird und ein Download endet, während sich ApkUp im Hintergrund befindet, blockiert modernes Android das unaufgeforderte Aufpoppen von Systemfenstern. ApkUp erkennt diesen Zustand automatisch und sendet stattdessen eine interaktive Benachrichtigung, über die der Nutzer den Android-Installationsdialog jederzeit mit einem Fingertipp aufrufen kann.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="-teil-3-ausführliche-häufige-fragen-faq--typische-fehlerbilder"></a>
## ❓ Teil 3: Ausführliche Häufige Fragen (FAQ) & Typische Fehlerbilder

<a name="31-brauche-ich-für-shizuku-root-rechte-auf-meinem-smartphone"></a>
### 3.1 Brauche ich für Shizuku Root-Rechte auf meinem Smartphone?
**Nein!** Ab Android 11 funktioniert Shizuku komplett **ohne Root** direkt über das integrierte *Drahtlose Debugging* von Android. Falls dein Gerät jedoch gerootet ist (z. B. mit Magisk, KernelSU oder APatch), kann Shizuku wahlweise auch direkt über Root gestartet werden – das geht dann sogar noch schneller ohne Kopplungscode.

---

<a name="32-verliere-ich-durch-shizuku-meine-herstellergarantie-oder-funktionieren-banking-apps-nicht-mehr"></a>
### 3.2 Verliere ich durch Shizuku meine Herstellergarantie oder funktionieren Banking-Apps nicht mehr?
**Nein, deine Garantie bleibt zu 100 % erhalten und alle Banking-Apps funktionieren normal weiter.** Da für Shizuku weder der Bootloader entsperrt noch das System verändert (gerootet) werden muss, bleibt die Sicherheitsprüfung von Google (*Play Integrity / SafetyNet*) sowie Samsung Knox vollkommen unangetastet.

---

<a name="33-warum-muss-ich-shizuku-nach-einem-kompletten-neustart-des-handys-neu-starten"></a>
### 3.3 Warum muss ich Shizuku nach einem kompletten Neustart des Handys neu starten?
Wenn dein Smartphone nicht gerootet ist, beendet Android beim kompletten Ausschalten oder Neustarten des Handys aus Sicherheitsgründen alle Debugging-Dienste.
- Du musst die Kopplung mit dem 6-stelligen Code **nicht** noch einmal machen!
- Es reicht nach einem Handy-Neustart völlig aus, kurz die Shizuku-App zu öffnen und einmal auf **„Starten“** zu tippen (dauert ca. 3 Sekunden).

---

<a name="34-fehler-drahtloses-debugging-ist-ausgegraut-und-lässt-sich-nicht-einschalten"></a>
### 3.4 Fehler: „Drahtloses Debugging“ ist ausgegraut und lässt sich nicht einschalten!
**Ursache:** Android erlaubt das Aktivieren von *Drahtlosem Debugging* nur dann, wenn dein Smartphone mit einem **WLAN-Netzwerk** verbunden ist.
- **Lösung:** Verbinde dein Handy kurz mit deinem WLAN zu Hause (oder einem mobilen Hotspot), starte Shizuku. Sobald in Shizuku *„Shizuku läuft“* steht, kannst du das WLAN problemlos wieder ausschalten – der Dienst bleibt trotzdem aktiv!

---

<a name="35-fehler-shizuku-sucht-endlos-nach-dem-kopplungsdienst-oder-die-code-eingabe-erscheint-nicht"></a>
### 3.5 Fehler: Shizuku sucht endlos nach dem Kopplungsdienst oder die Code-Eingabe erscheint nicht!
Dieses Verhalten tritt besonders häufig auf Smartphones von **Xiaomi (MIUI / HyperOS)**, **Oppo/Realme** und **Samsung** auf:
1. **Benachrichtigungsstil (Xiaomi):** Gehe in die Android-Einstellungen ➔ *Benachrichtigungen & Kontrollzentrum* ➔ *Benachrichtigungsstil* und stelle ihn von „MIUI“ auf **„Android“** (Klassisch) um. Andernfalls lässt sich das Textfeld zur Code-Eingabe in der Benachrichtigung nicht ausklappen.
2. **USB-Debugging (Sicherheitseinstellungen):** Auf Xiaomi-Geräten musst du in den Entwickleroptionen zusätzlich zum normalen *USB-Debugging* auch den Schalter **„USB-Debugging (Sicherheitseinstellungen)“** aktivieren.
3. **Berechtigung für Benachrichtigungen:** Stelle sicher, dass du der Shizuku-App erlaubt hast, Benachrichtigungen anzuzeigen.

---

<a name="36-fehler-shizuku-beendet-sich-nach-einiger-zeit-von-selbst-im-hintergrund-xiaomi-samsung-oneplus"></a>
### 3.6 Fehler: Shizuku beendet sich nach einiger Zeit von selbst im Hintergrund (Xiaomi, Samsung, OnePlus)!
Wenn Shizuku nach ein paar Stunden von selbst ausgeht, liegt das an aggressiven Energiespar-Mechanismen der Hersteller oder dem sogenannten *Phantom Process Killer* von Android 12/13:
- **Lösung 1 (Akku-Optimierung):** Halte das App-Icon von **Shizuku** gedrückt ➔ *App-Info* ➔ *Akku* und wähle **„Nicht eingeschränkt“** (Unrestricted).
- **Lösung 2 (Entwickleroptionen ab Android 13):** Aktiviere in den Entwickleroptionen den Schalter **„Überwachung untergeordneter Prozesse deaktivieren“** (*Disable child process restrictions*).
- Eine herstellerspezifische Anleitung findest du auch auf [DontKillMyApp.com](https://dontkillmyapp.com/).

---

<a name="37-was-passiert-wenn-shizuku-plötzlich-beendet-wird-während-apkup-ein-update-lädt"></a>
### 3.7 Was passiert, wenn Shizuku plötzlich beendet wird, während ApkUp ein Update lädt?
ApkUp stürzt nicht ab und das heruntergeladene Update geht nicht verloren! Wenn ApkUp feststellt, dass der Shizuku-Dienst im Moment der Installation nicht antwortet, wechselt die App **automatisch und nahtlos** auf den normalen Android-Paketinstaller um und zeigt dir einfach das klassische Android-Bestätigungsfenster an.

---

<a name="38-funktioniert-alle-aktualisieren-update-all-auch-ohne-shizuku"></a>
### 3.8 Funktioniert „Alle aktualisieren“ (Update All) auch ohne Shizuku?
**Ja, selbstverständlich.** Auch ohne Shizuku lädt ApkUp bei einem Tipp auf *„Alle aktualisieren“* alle Updates im Hintergrund herunter. Der einzige Unterschied ist, dass du ohne Shizuku am Ende für jede geladene App einmal kurz auf *„Aktualisieren“* im Android-Systemfenster tippen musst.

---

<a name="39-warum-erkennt-mein-smartphone-mit-shizuku-installierte-apps-als-vom-google-play-store-installiert"></a>
### 3.9 Warum erkennt mein Smartphone mit Shizuku installierte Apps als „Vom Google Play Store installiert“?
Das ist ein bewusster Vorteil von ApkUp! Wenn ApkUp eine App über Shizuku installiert, übergibt es Android den Parameter `-i com.android.vending` (die offizielle Kennung des Google Play Stores). Manche Apps verweigern sonst den Dienst oder blenden Warnmeldungen ein, wenn sie merken, dass sie außerhalb des Play Stores aktualisiert wurden. Durch diese Technik verhalten sich alle aktualisierten Apps so, als kämen sie direkt aus dem offiziellen Store.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="-teil-4-offizielle-links--weiterführende-hilfe"></a>
## 🔗 Teil 4: Offizielle Links & Weiterführende Hilfe

- 🌐 **Offizielle Shizuku-Webseite & Dokumentation:** [https://shizuku.rikka.app/](https://shizuku.rikka.app/)
- 📖 **Offizielles Shizuku-Einrichtungshandbuch (mit Bildern):** [https://shizuku.rikka.app/guide/setup/](https://shizuku.rikka.app/guide/setup/)
- ▶️ **Shizuku im Google Play Store:** [Play Store Link](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api)
- 💻 **Shizuku auf GitHub (Open Source Quellcode & APK-Releases):** [https://github.com/RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)
- 🔋 **Hilfe gegen Hintergrund-Beendigung nach Hersteller (Samsung, Xiaomi, Pixel, OnePlus):** [https://dontkillmyapp.com/](https://dontkillmyapp.com/)
- 🤖 **Android Entwickler-Dokumentation (Drahtloses Debugging):** [developer.android.com/tools/adb#wireless-android11-command-line](https://developer.android.com/tools/adb#wireless-android11-command-line)

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)
