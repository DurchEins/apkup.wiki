# Update-Quellen, Repository-Verknüpfung & Signaturschutz in ApkUp

Dieses Dokument erklärt, wie die fünf Update-Quellen in ApkUp zusammenarbeiten, wie du eigene GitHub-/GitLab-Projekte verknüpfst, wie ApkUp dich vor fehlerhaften Updates und Signaturkonflikten schützt und wie du jede Fehlermeldung selbstständig lösen kannst.

---

## 📑 Inhaltsverzeichnis
1. [🟢 Teil 1: Für alle verständlich erklärt (Leichte Sprache)](#-teil-1-für-alle-verständlich-erklärt-leichte-sprache)
   - [1.1 Welche Update-Quellen durchsucht ApkUp?](#11-welche-update-quellen-durchsucht-apkup)
   - [1.2 Neu ab v1.32: Direkter In-App-Download von APKMirror](#12-neu-ab-v132-direkter-in-app-download-von-apkmirror)
   - [1.3 Was ist eine „App-Signatur“ und warum ist sie so wichtig?](#13-was-ist-eine-app-signatur-und-warum-ist-sie-so-wichtig)
   - [1.4 Was passiert, wenn eine App in mehreren Quellen ein Update hat?](#14-was-passiert-wenn-eine-app-in-mehreren-quellen-ein-update-hat)
   - [1.5 Anleitung: Eine App mit einem eigenen GitHub- oder GitLab-Projekt verknüpfen](#15-anleitung-eine-app-mit-einem-eigenen-github--oder-gitlab-projekt-verknüpfen)
2. [💻 Teil 2: Technische Dokumentation für Experten & Profis](#-teil-2-technische-dokumentation-für-experten--profis)
   - [2.1 Parallele Multi-Source-Aggregation & Versions-Verifikation](#21-parallele-multi-source-aggregation--versions-verifikation)
   - [2.2 Kryptografische Signaturprüfung (SHA-1 & SHA-256) & Herkunftserkennung](#22-kryptografische-signaturprüfung-sha-1--sha-256--herkunftserkennung)
   - [2.3 Direkte APKMirror-Auflösung & sichere `.apkm` Split-Extraktion](#23-direkte-apkmirror-auflösung--sichere-apkm-split-extraktion)
   - [2.4 Google Play Store / Aurora Dispenser Resilienz & HTTP 429 Recovery](#24-google-play-store--aurora-dispenser-resilienz--http-429-recovery)
   - [2.5 Dreistufige Repository-Auflösung für GitHub & GitLab](#25-dreistufige-repository-auflösung-für-github--gitlab)
3. [❓ Teil 3: Ausführliche Häufige Fragen (FAQ) & Typische Fehlerbilder](#-teil-3-ausführliche-häufige-fragen-faq--typische-fehlerbilder)
   - [3.1 Warum zeigt ApkUp manchmal ein Warnsymbol wegen eines „Signaturkonflikts“ an?](#31-warum-zeigt-apkup-manchmal-ein-warnsymbol-wegen-eines-signaturkonflikts-an)
   - [3.2 Muss ich mich mit meinem persönlichen Google-Konto anmelden, um Play-Store-Updates zu laden?](#32-muss-ich-mich-mit-meinem-persönlichen-google-konto-anmelden-um-play-store-updates-zu-laden)
   - [3.3 Warum öffnet sich bei APKMirror manchmal trotzdem der Browser?](#33-warum-öffnet-sich-bei-apkmirror-manchmal-trotzdem-der-browser)
   - [3.4 Was sind `.apkm`-Dateien und kann ApkUp diese direkt installieren?](#34-was-sind-apkm-dateien-und-kann-apkup-diese-direkt-installieren)
   - [3.5 Wie verhindere ich, dass mir unfertige Testversionen (Alpha / Beta) angeboten werden?](#35-wie-verhindere-ich-dass-mir-unfertige-testversionen-alpha--beta-angeboten-werden)
   - [3.6 Unterstützt ApkUp auch selbstgehostete GitLab-Server (Self-Hosted GitLab)?](#36-unterstützt-apkup-auch-selbstgehostete-gitlab-server-self-hosted-gitlab)
   - [3.7 Typischer Fehler: „Paket steht mit einem bestehenden Paket in Konflikt“ (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`)](#37-typischer-fehler-paket-steht-mit-einem-bestehenden-paket-in-konflikt-install_failed_update_incompatible)
   - [3.8 Typischer Fehler: APKMirror zeigt ein Update an, aber die Webseite meldet „404 Not Found“](#38-typischer-fehler-apkmirror-zeigt-ein-update-an-aber-die-webseite-meldet-404-not-found)
   - [3.9 Typischer Fehler: Google Play Store Download bricht ab (`HTTP 429` oder Kauf-Apps)](#39-typischer-fehler-google-play-store-download-bricht-ab-http-429-oder-kauf-apps)
   - [3.10 Typischer Fehler: GitHub-Updates werden kurzzeitig nicht gefunden (`HTTP 403 Rate Limit`)](#310-typischer-fehler-github-updates-werden-kurzzeitig-nicht-gefunden-http-403-rate-limit)
4. [🛠️ Teil 4: Häufige Fehlermeldungen & Selbsthilfe (Troubleshooting)](#-teil-4-häufige-fehlermeldungen--selbsthilfe-troubleshooting)
   - [4.1 DNS-Fehler / Server nicht erreichbar](#41-dns-fehler--server-nicht-erreichbar)
   - [4.2 Netzwerk-Timeout / Zeitüberschreitung](#42-netzwerk-timeout--zeitüberschreitung)
   - [4.3 Auth-Fehler & Rate-Limit (HTTP 401 / 403 / 429)](#43-auth-fehler--rate-limit-http-401--403--429)
   - [4.4 Serverfehler & Nicht gefunden (HTTP 404 / 500 / 502 / 503)](#44-serverfehler--nicht-gefunden-http-404--500--502--503)
   - [4.5 APKMirror Cloudflare-Schutz & Browser-Fallback](#45-apkmirror-cloudflare-schutz--browser-fallback)
   - [4.6 Installation fehlgeschlagen & Signaturkonflikte](#46-installation-fehlgeschlagen--signaturkonflikte)
   - [4.7 Repository-Verknüpfung & Kein passendes APK-Asset](#47-repository-verknüpfung--kein-passendes-apk-asset)
5. [🔗 Teil 5: Offizielle Links & Weiterführende Hilfe](#-teil-5-offizielle-links--weiterführende-hilfe)

---

<a name="-teil-1-für-alle-verständlich-erklärt-leichte-sprache"></a>
## 🟢 Teil 1: Für alle verständlich erklärt (Leichte Sprache)

<a name="11-welche-update-quellen-durchsucht-apkup"></a>
### 1.1 Welche Update-Quellen durchsucht ApkUp?
ApkUp kombiniert fünf der wichtigsten und sichersten Quellen für Android-Apps unter einer einzigen Oberfläche. Du kannst jede Quelle in den Einstellungen einzeln ein- oder ausschalten:

| Quelle | Wofür sie ideal ist | Besonderheit in ApkUp |
| :--- | :--- | :--- |
| **Google Play Store** | Alle normalen Alltags-Apps (Messenger, Browser, Tools). | Funktioniert komplett anonym ohne eigenes Google-Konto. |
| **APKMirror** | Schnelle Updates großer Hersteller-Apps, noch bevor der Play Store sie auf deinem Handy freischaltet. | Prüft automatisch, ob das Update exakt zu deinem Prozessor und deiner Bildschirmauflösung passt. |
| **IzzyOnDroid** | Freie, quelloffene Apps (Open Source) ohne Werbung und ohne Tracker. | Strenge Sicherheitsprüfung jeder einzelnen Datei über digitale Prüfsummen. |
| **GitHub** | Beliebte Open-Source-Projekte direkt vom Entwickler (z. B. NewPipe, Mihon, Seal, Obtainium, ApkUp selbst). | Erkennt viele bekannte Apps bereits automatisch ab Werk. |
| **GitLab** | Projekte, die auf GitLab entwickelt werden (z. B. Aurora Store, VLC, Briar, F-Droid). | Unterstützt sowohl `gitlab.com` als auch eigene Server. |

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="12-neu-ab-v132-direkter-in-app-download-von-apkmirror"></a>
### 1.2 Neu ab v1.32: Direkter In-App-Download von APKMirror
Früher musste für jedes Update von **APKMirror** umständlich der Web-Browser geöffnet werden, wo man sich durch Werbung und mehrere Download-Seiten klicken musste.

**Seit Version 1.32 übernimmt ApkUp das vollautomatisch für dich:**
- Wenn du bei einem APKMirror-Update auf **„Aktualisieren“** tippst, sucht ApkUp im Hintergrund selbstständig den Download-Link, lädt die Datei herunter und installiert sie direkt in der App.
- Du findest den Schalter dafür in den **Einstellungen ➔ Quellen ➔ Direkter Download von APKMirror**.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="13-was-ist-eine-app-signatur-und-warum-ist-sie-so-wichtig"></a>
### 1.3 Was ist eine „App-Signatur“ und warum ist sie so wichtig?
Jede Android-App trägt ein unsichtbares, fälschungssicheres Siegel ihres Entwicklers – die sogenannte **digitale Signatur**.
- Android lässt ein Update **nur dann** zu, wenn die neue Version exakt dasselbe Siegel trägt wie die Version, die bereits auf deinem Smartphone installiert ist.
- Dadurch wird verhindert, dass ein Angreifer eine gefälschte Version einer App (z. B. deiner Banking-App) über deine echte App drüberinstallieren kann.
- **Was ApkUp für dich tut:** ApkUp vergleicht bereits bei der Update-Suche die Signaturen! Wenn eine Datei auf APKMirror oder IzzyOnDroid nicht das exakt passende Siegel deiner installierten App besitzt, wird sie automatisch ausgefiltert, damit du keine Fehlermeldungen beim Installieren bekommst.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="14-was-passiert-wenn-eine-app-in-mehreren-quellen-ein-update-hat"></a>
### 1.4 Was passiert, wenn eine App in mehreren Quellen ein Update hat?
Viele Apps gibt es gleichzeitig auf GitHub, IzzyOnDroid und im Play Store.
- Damit deine Update-Liste nicht unübersichtlich wird, zeigt ApkUp jede App **nur einmal** an und wählt automatisch die beste und passendste Quelle für dich aus.
- Wenn du auf eine Update-Karte tippst, öffnet sich das **Detail-Fenster**: Dort siehst du unter *„Alternative Quellen“* auch alle anderen Orte, an denen das Update verfügbar ist, und kannst mit einem Fingertipp frei wählen, von wo du es laden möchtest!

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="15-anleitung-eine-app-mit-einem-eigenen-github--oder-gitlab-projekt-verknüpfen"></a>
### 1.5 Anleitung: Eine App mit einem eigenen GitHub- oder GitLab-Projekt verknüpfen
ApkUp kennt viele bekannte Open-Source-Apps (wie *NewPipe*, *Seal* oder *Mihon*) bereits von Haus aus. Wenn du eine spezielle App installiert hast, die ihre Updates auf GitHub oder GitLab veröffentlicht, kannst du sie kinderleicht verknüpfen:

1. Wechsle unten in der Navigationsleiste auf den Reiter **„Apps“**.
2. Suche die gewünschte App und tippe darauf.
3. Wähle **„Repository verknüpfen (GitHub / GitLab)“**.
4. Kopiere einfach den kompletten Link zur GitHub-Seite (z. B. `https://github.com/TeamNewPipe/NewPipe`) oder den Kurznamen (`TeamNewPipe/NewPipe`) in das Feld und tippe auf **Speichern**.
5. Ab sofort prüft ApkUp bei jeder Suche automatisch, ob der Entwickler dort eine neue Version veröffentlicht hat!

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="-teil-2-technische-dokumentation-für-experten--profis"></a>
## 💻 Teil 2: Technische Dokumentation für Experten & Profis

<a name="21-parallele-multi-source-aggregation--versions-verifikation"></a>
### 2.1 Parallele Multi-Source-Aggregation & Versions-Verifikation
ApkUp führt die Abfragen aller aktivierten Quellen parallel und isoliert voneinander aus. Dadurch blockiert ein Netzwerkausfall oder ein langsamer Server einer einzelnen Quelle niemals die Ergebnisse der übrigen Quellen:

```mermaid
flowchart LR
    Installed["Lokaler Paket-Scanner\n(Installierte Apps + Zertifikate)"] --> Orchestrator["Update-Aggregator"]
    
    Orchestrator --> Play["Google Play Store\n(Anonyme gplayapi)"]
    Orchestrator --> AM["APKMirror\n(REST v2 Batch API)"]
    Orchestrator --> Izzy["IzzyOnDroid\n(Repo-Index + SHA-256)"]
    Orchestrator --> GH["GitHub\n(REST API Releases)"]
    Orchestrator --> GL["GitLab\n(API v4 Releases)"]
    
    Play & AM & Izzy & GH & GL --> Dedupe["Deduplizierung, Signatur-\n& Versions-Verifikation"]
    Dedupe --> UI["Update-Übersicht\n(Primärkarte + Alternative Quellen)"]
```

**Zweistufige Versions-Verifikation:**
Um Fehlalarme (*False Positives*) durch uneinheitliche Versionsbezeichnungen verschiedener Repositories auszuschließen, prüft ApkUp vor der Anzeige zwei Kriterien:
1. Strikt höhere interne Android-Build-Nummer (`versionCode`), sofern die Quelle diese im Index bereitstellt.
2. Semantische Abweichung des normalisierten Versions-Strings (nach Bereinigung führender `v`/`V`-Präfixe und Leerzeichen).

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="22-kryptografische-signaturprüfung-sha-1--sha-256--herkunftserkennung"></a>
### 2.2 Kryptografische Signaturprüfung (SHA-1 & SHA-256) & Herkunftserkennung
Beim Einlesen der installierten Pakete über den Android `PackageManager` (`GET_SIGNING_CERTIFICATES` ab Android 9 / API 28) berechnet ApkUp für jede installierte App sowohl den **SHA-1**- als auch den **SHA-256**-Fingerabdruck des Signaturzertifikats:
- **APKMirror:** Gleicht den SHA-1-Fingerabdruck des angebotenen Releases hart gegen das lokale Zertifikat der installierten App ab. Stimmen die Signaturen nicht überein, wird das Update automatisch verworfen.
- **IzzyOnDroid:** Gleicht das lokale Zertifikat gegen den im Repository-Index hinterlegten `signer`-Hash (SHA-256) ab.
- **Herkunftserkennung (Install Origin):**
  Über `PackageManager.getInstallSourceInfo()` ermittelt ApkUp den ursprünglichen Installer einer App (z. B. Google Play Store, F-Droid, APKMirror oder Sideload). Wenn eine ursprünglich über **F-Droid** oder **ReVanced** installierte App ein Update aus einer Quelle ohne vorab prüfbare Zertifikats-Metadaten (wie GitHub-Releases oder Play Store) erhält, blendet ApkUp präventiv einen Hinweis auf einen möglichen Signaturkonflikt ein.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="23-direkte-apkmirror-auflösung--sichere-apkm-split-extraktion"></a>
### 2.3 Direkte APKMirror-Auflösung & sichere `.apkm` Split-Extraktion
Da die öffentliche Metadaten-Schnittstelle von APKMirror lediglich den Link zur Web-Variantenseite liefert, nutzt ApkUp für direkte Downloads einen dreistufigen Link-Resolver mit integriertem Schutz:

1. **Dreistufige Link-Auflösung:**
   - **Stufe 1 (Variantenseite):** Auslesen des Download-Schlüssels und automatische Erkennung, ob eine klassische Einzel-APK oder ein Split-Bundle (`.apkm`) vorliegt.
   - **Stufe 2 (Download-Zwischenseite):** Extraktion des zeitlich signierten Token-Links.
   - **Stufe 3 (CDN-Weiterleitung):** Auflösung des finalen Paket-Streams.
2. **Höfliches Rate-Limiting & Cloudflare-Fallback:**
   - Um die Server von APKMirror zu schonen, hält ApkUp zwischen aufeinanderfolgenden Auflösungen automatisch einen Mindestabstand ein.
   - Verlangt die vorgeschaltete Cloudflare-Firewall eine interaktive Sicherheitsprüfung (`HTTP 403`, `HTTP 429` oder Captcha-Challenge), bricht ApkUp nicht mit einem Fehler ab, sondern leitet für diese App automatisch auf den System-Browser weiter.
3. **Gehärtete `.apkm`-Entpackung & Format-Erkennung:**
   - Prüft jede geladene Datei anhand ihrer echten ZIP-Struktur (`AndroidManifest.xml` im Wurzelverzeichnis = klassische Einzel-APK; eingebettete `.apk`-Einträge ohne Wurzel-Manifest = `.apkm` Split-Bundle).
   - Schützt vor **Zip-Slip-Angriffen** (*Path Traversal*), indem Archiv-Einträge mit relativen Pfadsprüngen (`..`) oder Unterordnern strikt abgewiesen werden.
   - Löscht bei unvollständigen Downloads oder Verbindungsabbrüchen sofort alle partiell entpackten Teildateien aus dem Zwischenspeicher.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="24-google-play-store--aurora-dispenser-resilienz--http-429-recovery"></a>
### 2.4 Google Play Store / Aurora Dispenser Resilienz & HTTP 429 Recovery
Für anonyme Google-Play-Abfragen verwendet ApkUp temporäre Gast-Sitzungen über die Aurora-Dispenser-Infrastruktur. Da diese anonymen Konten von vielen Nutzern weltweit geteilt werden, kann Google einzelne Sitzungen kurzzeitig drosseln (`HTTP 429 Too Many Requests`):
- **Synchronisierter Sitzungs-Wechsel:** Stößt ein Download auf ein `HTTP 429`-Ratenlimit, verwirft ApkUp das gedrosselte Gast-Token und fordert synchronisiert eine frische Gast-Sitzung an. Parallele Downloads teilen sich diese neue Sitzung automatisch, ohne mehrere Anfragen gleichzeitig an den Token-Dispenser zu senden.
- **Dispenser-Schonung (Cooldown):** Zwischen erzwungenen Sitzungs-Erneuerungen hält ApkUp eine feste Abklingzeit ein, um die öffentliche Dispenser-Infrastruktur niemals zu überlasten.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="25-dreistufige-repository-auflösung-für-github--gitlab"></a>
### 2.5 Dreistufige Repository-Auflösung für GitHub & GitLab
Um den technischen Android-Paketnamen (z. B. `org.schabi.newpipe`) dem richtigen Projekt auf GitHub oder GitLab zuzuordnen, arbeitet ApkUp nach einer dreistufigen Prioritätskaskade:
1. **Priorität 1 – Eigene Nutzer-Verknüpfung:** Vom Nutzer im Reiter *Apps* manuell hinterlegte Projekte (unterstützt vollständige URLs, `Eigentümer/Projekt`-Kurzformen sowie selbstgehostete GitLab-Domains).
2. **Priorität 2 – Integrierte Projektdatenbank:** Eine in ApkUp mitgelieferte Zuordnungsliste für bekannte Open-Source-Apps.
3. **Priorität 3 – Automatische Quellcode-Erkennung:** Während des Abgleichs mit dem IzzyOnDroid-Verzeichnis übernimmt ApkUp automatisch die dort hinterlegten offiziellen GitHub- und GitLab-Projektadressen deiner installierten Apps.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="-teil-3-ausführliche-häufige-fragen-faq--typische-fehlerbilder"></a>
## ❓ Teil 3: Ausführliche Häufige Fragen (FAQ) & Typische Fehlerbilder

<a name="31-warum-zeigt-apkup-manchmal-ein-warnsymbol-wegen-eines-signaturkonflikts-an"></a>
### 3.1 Warum zeigt ApkUp manchmal ein Warnsymbol wegen eines „Signaturkonflikts“ an?
Wenn du eine App ursprünglich über **F-Droid** installiert hast, wurde diese App meistens von den F-Droid-Servern mit einem eigenen F-Droid-Schlüssel signiert. Wenn derselbe Entwickler nun ein Update auf **GitHub** oder im **Google Play Store** veröffentlicht, nutzt er dort seinen eigenen Entwicklerschlüssel.
- Android verbietet das direkte Überschreiben, wenn die Schlüssel unterschiedlich sind.
- ApkUp warnt dich deshalb vorab! Wenn du zur anderen Quelle wechseln möchtest, musst du die alte App einmal deinstallieren (dabei gehen die Daten in dieser App verloren) und sie danach frisch aus der neuen Quelle installieren.

---

<a name="32-muss-ich-mich-mit-meinem-persönlichen-google-konto-anmelden-um-play-store-updates-zu-laden"></a>
### 3.2 Muss ich mich mit meinem persönlichen Google-Konto anmelden, um Play-Store-Updates zu laden?
**Nein!** ApkUp fragt dich niemals nach deinem Google-Konto oder Passwort. Für alle Abfragen und Downloads aus dem Google Play Store nutzt ApkUp temporäre, vollkommen anonyme Gast-Sitzungen. Deine Privatsphäre bleibt zu 100 % geschützt.

---

<a name="33-warum-öffnet-sich-bei-apkmirror-manchmal-trotzdem-der-browser"></a>
### 3.3 Warum öffnet sich bei APKMirror manchmal trotzdem der Browser?
APKMirror schützt seine Webseite mit dem Sicherheitsdienst *Cloudflare* gegen übermäßige automatische Abfragen.
- Wenn du sehr viele Apps von APKMirror kurz hintereinander herunterlädst oder Cloudflare für eine bestimmte App eine Sicherheitsabfrage (Captcha / *„Bestätige, dass du ein Mensch bist“*) verlangt, erkennt ApkUp das sofort.
- Anstatt mit einer Fehlermeldung abzubrechen, öffnet ApkUp für diese App automatisch deinen Browser, damit du die Datei dort problemlos herunterladen kannst.

---

<a name="34-was-sind-apkm-dateien-und-kann-apkup-diese-direkt-installieren"></a>
### 3.4 Was sind `.apkm`-Dateien und kann ApkUp diese direkt installieren?
Früher bestand eine Android-App immer aus einer einzigen `.apk`-Datei. Heute liefern Google und APKMirror viele Apps als sogenanntes **Split-Bundle** (auf APKMirror mit der Dateiendung `.apkm`) aus – das ist ein Paket, das die Haupt-App plus separate Sprach- und Grafikdateien enthält.
- Normale Dateimanager können `.apkm`-Dateien nicht öffnen.
- **ApkUp beherrscht `.apkm` nativ:** Die App entpackt das Paket im Hintergrund automatisch und setzt alle Einzelteile für Android wieder nahtlos zusammen!

---

<a name="35-wie-verhindere-ich-dass-mir-unfertige-testversionen-alpha--beta-angeboten-werden"></a>
### 3.5 Wie verhindere ich, dass mir unfertige Testversionen (Alpha / Beta) angeboten werden?
In den **Einstellungen ➔ Update-Filter** findest du zwei Schalter:
- **Alpha-Versionen ignorieren** (standardmäßig eingeschaltet)
- **Beta-Versionen ignorieren** (standardmäßig eingeschaltet)
So erhältst du im Alltag nur stabile, fertige Hauptversionen. Wenn du hingegen gerne Vorabversionen testest, kannst du die Schalter dort jederzeit deaktivieren.

---

<a name="36-unterstützt-apkup-auch-selbstgehostete-gitlab-server-self-hosted-gitlab"></a>
### 3.6 Unterstützt ApkUp auch selbstgehostete GitLab-Server (Self-Hosted GitLab)?
**Ja!** Wenn du im Reiter *Apps* ein Repository verknüpfst, kannst du nicht nur Links von `gitlab.com` einfügen, sondern auch vollständige URLs zu privaten oder unabhängigen GitLab-Instanzen (wie z. B. `https://gitlab.gnome.org/...` oder Firmen-GitLabs). ApkUp erkennt den Hostnamen automatisch und fragt die dortige API v4 ab.

---

<a name="37-typischer-fehler-paket-steht-mit-einem-bestehenden-paket-in-konflikt-install_failed_update_incompatible"></a>
### 3.7 Typischer Fehler: „Paket steht mit einem bestehenden Paket in Konflikt“ (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`)
Wenn das Android-System während der Installation abbricht und meldet *„App wurde nicht installiert, da das Paket mit einem bestehenden Paket in Konflikt steht“*, liegt immer einer von zwei Gründen vor:
1. **Unterschiedliche Entwickler-Signatur:** Deine aktuell installierte App stammt aus einer anderen Quelle (z. B. F-Droid oder eine gepatchte ReVanced-/Mod-Version) als das heruntergeladene Update (z. B. GitHub oder Google Play Store).
   - **Lösung:** Wähle im Detail-Fenster von ApkUp unter *„Alternative Quellen“* die Quelle aus, aus der du die App ursprünglich installiert hast – oder deinstalliere die alte Version vorab einmal komplett.
2. **Versions-Downgrade:** Die heruntergeladene Datei hat eine niedrigere interne Build-Nummer als die bereits installierte Version. ApkUp verhindert dies im Normalfall bereits automatisch bei der Update-Suche.

---

<a name="38-typischer-fehler-apkmirror-zeigt-ein-update-an-aber-die-webseite-meldet-404-not-found"></a>
### 3.8 Typischer Fehler: APKMirror zeigt ein Update an, aber die Webseite meldet „404 Not Found“
Dieses Phänomen ist ein bekanntes Verhalten der APKMirror-Server:
- Wenn eine neue App-Version bei APKMirror hochgeladen wird, trägt das Backend sie oft **sofort** in die automatische Such-Datenbank ein, noch bevor ein Moderator die zugehörige Download-Webseite freigeschaltet hat oder während der Server-Cache noch aktualisiert wird.
- **Wie ApkUp damit umgeht:** ApkUp prüft im Hintergrund bereits die Erreichbarkeit der Zielseite und filtert noch nicht freigeschaltete Einträge (`HTTP 404` / `503`) aus. Sollte eine Seite genau im Moment des Antipps noch nicht freigeschaltet sein, warte einfach 15–30 Minuten, bis APKMirror die Prüfung abgeschlossen hat.

---

<a name="39-typischer-fehler-google-play-store-download-bricht-ab-http-429-oder-kauf-apps"></a>
### 3.9 Typischer Fehler: Google Play Store Download bricht ab (`HTTP 429` oder Kauf-Apps)
Beim Laden aus dem Google Play Store über die anonyme Gast-Sitzung gibt es zwei typische Stolpersteine:
1. **Server-Limit erreicht (`HTTP 429 Too Many Requests`):** Weil sich viele Nutzer weltweit die anonymen Gast-Konten teilen, blockiert Google ein solches Gast-Konto manchmal kurzzeitig. **Seit ApkUp v1.32** erkennt die App diesen Fehler vollautomatisch, wechselt im Hintergrund auf eine frische Gast-Sitzung und setzt deinen Download ohne Abbruch fort!
2. **Kostenpflichtige Apps (Kauf-Apps) oder regionale Sperren:** Da du in ApkUp anonym (ohne dein eigenes Google-Konto) unterwegs bist, weiß Google nicht, welche kostenpflichtigen Apps du gekauft hast. Kostenpflichtige Apps müssen daher direkt über die offizielle Google Play Store App aktualisiert werden.

---

<a name="310-typischer-fehler-github-updates-werden-kurzzeitig-nicht-gefunden-http-403-rate-limit"></a>
### 3.10 Typischer Fehler: GitHub-Updates werden kurzzeitig nicht gefunden (`HTTP 403 Rate Limit`)
Die öffentliche Schnittstelle von GitHub erlaubt ohne Anmeldung maximal **60 Abfragen pro Stunde und IP-Adresse**.
- Wenn du sehr viele GitHub-Apps verknüpft hast und innerhalb weniger Minuten mehrfach hintereinander manuell nach Updates suchst (oder ein öffentliches WLAN / VPN mit vielen anderen Nutzern teilst), kann dieses Stundenlimit von GitHub erreicht werden.
- **Lösung:** Du kannst in den **Einstellungen ➔ Quellen ➔ GitHub Personal Access Token** optional einen kostenlosen GitHub-Token hinterlegen (erhöht das Limit von 60 auf **5.000 Abfragen pro Stunde**), oder einfach kurz warten, bis GitHub das Stundenkontingent automatisch zurücksetzt.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="-teil-4-häufige-fehlermeldungen--selbsthilfe-troubleshooting"></a>
## 🛠️ Teil 4: Häufige Fehlermeldungen & Selbsthilfe (Troubleshooting)

Wenn im Reiter **„Updates“** ein rotes Hinweis-Banner (z. B. *„Prüfung fehlgeschlagen (…) — Wiki-Hilfe ↗“*) oder eine Fehlermeldung beim Herunterladen erscheint, findest du hier die genaue Ursache und **wie du das Problem sofort selbst lösen kannst**.

<a name="41-dns-fehler--server-nicht-erreichbar"></a>
### 4.1 DNS-Fehler / Server nicht erreichbar
* **Anzeige in ApkUp:** `<Quelle>-Prüfung fehlgeschlagen (DNS-Fehler)`
* **Was bedeutet das?** Dein Smartphone konnte den Servernamen der Update-Quelle (z. B. `apkmirror.com`, `apt.izzysoft.de` oder `api.github.com`) nicht in eine Internetadresse auflösen.
* **So löst du das Problem selbst:**
  1. **Werbeblocker / Privates DNS prüfen:** Nutzt du *AdGuard*, *RethinkDNS*, *NextDNS*, *Blokada* oder ein *Privates DNS* in den Android-Systemeinstellungen? Manche Filterlisten blockieren versehentlich APKMirror oder GitHub-Server. Schalte den Filter testweise kurz für 1 Minute aus.
  2. **WLAN / Mobilfunk wechseln:** Schalte kurz das WLAN aus und wieder ein oder wechsle kurz ins Mobilfunknetz, um den DNS-Zwischenspeicher deines Geräts zu leeren.

---

<a name="42-netzwerk-timeout--zeitüberschreitung"></a>
### 4.2 Netzwerk-Timeout / Zeitüberschreitung
* **Anzeige in ApkUp:** `<Quelle>-Prüfung fehlgeschlagen (Netzwerk-Timeout)`
* **Was bedeutet das?** Der Server der Quelle hat innerhalb der Wartezeit nicht schnell genug geantwortet oder die Datenverbindung ist während der Übertragung abgebrochen.
* **Was macht ApkUp automatisch?** Alle anderen aktivierten Update-Quellen laufen unabhängig weiter und zeigen ihre gefundenen Updates trotzdem sofort an.
* **So löst du das Problem selbst:**
  1. **VPN prüfen:** Falls du ein VPN nutzt, wechsle den VPN-Serverstandort oder trenne das VPN kurzzeitig.
  2. **Einstellung „Nur über WLAN herunterladen“ prüfen:** Wenn du unterwegs im Mobilfunknetz bist, prüfe unter **Setup ➔ Installation & Berechtigungen**, ob der Schalter *„Nur über WLAN herunterladen“* aktiv ist.
  3. **Erneut prüfen:** Ziehe die Update-Liste nach 1–2 Minuten einfach einmal nach unten (*Pull-to-Refresh*).

---

<a name="43-auth-fehler--rate-limit-http-401--403--429"></a>
### 4.3 Auth-Fehler & Rate-Limit (HTTP 401 / 403 / 429)
* **Anzeige in ApkUp:** `Auth-Fehler / HTTP 401`, `HTTP 403` oder `HTTP 429`
* **Was bedeutet das?** Die Quelle drosselt vorübergehend die Anzahl der anonymen Abfragen (*Rate Limit*) oder ein hinterlegter API-Token ist abgelaufen.
* **So löst du das Problem selbst (je nach Quelle):**
  * **Google Play Store (`Auth-Fehler / HTTP 429`):** Die öffentlichen Aurora-Gast-Server sind kurzzeitig ausgelastet. ApkUp wechselt beim nächsten Versuch automatisch auf eine frische Gast-Sitzung – warte einfach 1–2 Minuten und aktualisiere erneut.
  * **GitHub (`HTTP 403` / `HTTP 401`):** Ohne Token erlaubt GitHub nur 60 Abfragen pro Stunde. Hinterlege unter **Setup ➔ Update-Quellen ➔ GitHub-Token konfigurieren** einen kostenlosen *Personal Access Token* (erhöht das Limit sofort auf **5.000 Abfragen/Stunde**). Bei `HTTP 401` ist dein eingetragener Token abgelaufen oder ungültig – lösche oder erneuere ihn dort.
  * **GitLab (`HTTP 401` / `HTTP 403`):** Prüfe unter **Setup ➔ Update-Quellen ➔ GitLab-Token konfigurieren**, ob dein Token noch gültig ist und die Berechtigung `read_api` besitzt.

---

<a name="44-serverfehler--nicht-gefunden-http-404--500--502--503"></a>
### 4.4 Serverfehler & Nicht gefunden (HTTP 404 / 500 / 502 / 503)
* **Anzeige in ApkUp:** `HTTP 404`, `HTTP 500`, `HTTP 502` oder `HTTP 503`
* **Was bedeutet das?**
  * **`HTTP 500 / 502 / 503`:** Der Server der Update-Quelle (z. B. GitHub, Google Play Dispenser oder IzzyOnDroid) hat eine kurzzeitige technische Störung oder wird gerade gewartet.
  * **`HTTP 404`:** Ein verknüpftes GitHub-/GitLab-Projekt wurde umbenannt/gelöscht oder eine brandneue APKMirror-Seite ist noch in der Moderatoren-Freischaltung (siehe [Abschnitt 3.8](#38-typischer-fehler-apkmirror-zeigt-ein-update-an-aber-die-webseite-meldet-404-not-found)).
* **So löst du das Problem selbst:**
  * Bei **`HTTP 5xx`** liegt kein Fehler auf deinem Handy vor – warte einfach ein paar Minuten, bis der Serverbetreiber die Wartung beendet hat.
  * Bei **`HTTP 404`** auf GitHub/GitLab prüfe im Reiter **„Apps“** über das Link-Symbol der betroffenen App, ob der Repository-Name (`Eigentümer/Projekt`) noch stimmt.

---

<a name="45-apkmirror-cloudflare-schutz--browser-fallback"></a>
### 4.5 APKMirror Cloudflare-Schutz & Browser-Fallback
* **Anzeige in ApkUp:** *„APKMirror blockiert den direkten Abruf (Cloudflare-Schutz). Öffne Browser als Fallback…“*
* **Was bedeutet das?** APKMirror schützt seine Server mit *Cloudflare*. Wenn Cloudflare für deine aktuelle IP-Adresse (oft bei VPN-Nutzung oder nach vielen schnellen Downloads) eine menschliche Bestätigung (*Captcha*) verlangt, darf die App den Download nicht stumm im Hintergrund erzwingen.
* **So löst du das Problem selbst:**
  1. **Im geöffneten Browser laden:** Löse im automatisch geöffneten Browser kurz die Cloudflare-Bestätigung – der Download startet dort sofort.
  2. **Dauerhaft vermeiden:** Deaktiviere bei APKMirror-Downloads ggf. dein VPN oder lade Updates in kleineren Gruppen statt 20 Apps gleichzeitig.

---

<a name="46-installation-fehlgeschlagen--signaturkonflikte"></a>
### 4.6 Installation fehlgeschlagen & Signaturkonflikte
* **Anzeige in ApkUp:** *„Installation für <App> fehlgeschlagen“* oder Android-Meldung *„App wurde nicht installiert“*
* **Häufigste Ursachen & direkte Selbsthilfe:**
  1. **Abgebrochene Installation ohne erneuten Download fortsetzen:** Wenn du den Android-Installationsdialog versehentlich weggetippt hast, musst du die Datei **nicht** neu herunterladen! Solange die Datei im Cache liegt, zeigt der Button auf der Update-Karte **„Installieren“** (statt *„Aktualisieren“*) an und startet den Installer sofort ohne Wartezeit.
  2. **Signaturkonflikt (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`):** Die installierte App stammt aus einer anderen Quelle (z. B. F-Droid oder ReVanced) als das Update. Tippe auf die Update-Karte und wähle unter **„Alternative Quellen“** die ursprüngliche Quelle aus (siehe [Abschnitt 3.1](#31-warum-zeigt-apkup-manchmal-ein-warnsymbol-wegen-eines-signaturkonflikts-an)).
  3. **Fehlende Berechtigung „Unbekannte Apps installieren“:** Öffne **Setup ➔ Erweiterte Einstellungen** und prüfe, ob bei *„Unbekannte Apps installieren“* der grüne Status **„Erteilt ✓“** steht.
  4. **Speicherplatz voll (`INSTALL_FAILED_INSUFFICIENT_STORAGE`):** Für das Entpacken großer Apps (besonders `.apkm` Split-Bundles) benötigt Android kurzzeitig etwa das Doppelte der Dateigröße an freiem Speicherplatz.

---

<a name="47-repository-verknüpfung--kein-passendes-apk-asset"></a>
### 4.7 Repository-Verknüpfung & Kein passendes APK-Asset
* **Anzeige in ApkUp:** *„Kein öffentliches GitHub-Release gefunden“*, *„Keine .apk-Datei im neuesten Release enthalten“* oder *„Kein zur Geräte-Architektur passendes APK-Asset gefunden“*
* **Was bedeutet das?** Das verknüpfte GitHub-/GitLab-Projekt existiert zwar, aber der Entwickler hat im neuesten Release entweder nur Quellcode (`.zip`/`.tar.gz`) hochgeladen oder ausschließlich APK-Dateien für andere Prozessoren (z. B. nur `x86_64` für PCs statt `arm64-v8a` für Smartphones) bereitgestellt.
* **So löst du das Problem selbst:**
  1. Tippe im Reiter **„Apps“** bei der App auf das Link-Symbol und prüfe, ob das offizielle Haupt-Repository des Entwicklers eingetragen ist.
  2. Falls der Entwickler auf GitHub keine fertigen `.apk`-Dateien mehr anhängt, entferne die manuelle Verknüpfung, damit ApkUp die App stattdessen über **IzzyOnDroid**, **APKMirror** oder den **Google Play Store** aktualisiert.

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)

---

<a name="-teil-5-offizielle-links--weiterführende-hilfe"></a>
## 🔗 Teil 5: Offizielle Links & Weiterführende Hilfe

Hier findest du weiterführende Informationen und offizielle Dokumentationen zu allen unterstützten Update-Quellen und Sicherheitsmechanismen:

- 📦 **APKMirror – Offizielle FAQ & Sicherheit:** [apkmirror.com/faq](https://www.apkmirror.com/faq/) *(Hintergründe zur Signaturprüfung und `.apkm` Split-Bundles)*
- 🛡️ **IzzyOnDroid – Repository-Dokumentation:** [apt.izzysoft.de/fdroid](https://apt.izzysoft.de/fdroid/) *(Überblick über das kuratierte Open-Source-Repository)*
- 🐙 **GitHub – Dokumentation zu Releases:** [docs.github.com – About Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) *(Wie Entwickler APK-Dateien auf GitHub veröffentlichen)*
- 🦊 **GitLab – Releases & API-Dokumentation:** [docs.gitlab.com – Releases](https://docs.gitlab.com/ee/user/project/releases/)
- 🔐 **Android Developers – App-Signatur (App Signing):** [developer.android.com/studio/publish/app-signing](https://developer.android.com/studio/publish/app-signing) *(Offizielle Erklärung von Google, warum Android-Updates immer denselben kryptografischen Schlüssel benötigen)*

[⬆️ Zurück zum Inhaltsverzeichnis](#-inhaltsverzeichnis)
