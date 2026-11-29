<p align="center">
  <img src="docs/bilder/app-icon.png" width="96" height="96" alt="App-Symbol von Grubenberechnung">
</p>

<h1 align="center">Grubenberechnung</h1>

<p align="center">
  Grubenfaktor-Berechnung für den Tiefbau<br>
  <sub>Ein Produkt der Ordwin Systems UG (haftungsbeschränkt)</sub>
</p>

<p align="center">
  <a href="https://github.com/TTim-Creator/Grubenberechnung-Releases/releases/latest"><b>Download</b></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#erste-schritte-und-lizenzaktivierung">Lizenz</a> ·
  <a href="#fehlerbehebung-und-häufige-fragen">Hilfe</a> ·
  <a href="#support">Support</a>
</p>

> Version 2.0 befindet sich in der finalen Freigabe. Die direkten Download-Links unten sind ab der Veröffentlichung von Version 2.0 aktiv; bis dahin steht unter Releases die bisherige Version bereit.

Grubenberechnung ermittelt für jede Baugrube aus Breite und Tiefe den Breiten- und den Tiefenfaktor (B- und T-Faktor) und
verwaltet Ihre Berechnungen übersichtlich nach Aufträgen. Ergebnisse geben Sie als PDF-Bericht, Excel-Datei oder CSV weiter.
Zusätzlich ermittelt der Grubenfaktor-Rechner je Auftrag aus Länge und Breite den Grubenfaktor nach Vertragsgrundlage.
Die Anwendung läuft unter Windows, macOS und Linux; Ihre Daten bleiben auf Ihrem Computer.

---

## Inhalt

- [Download](#download)
- [Funktionen](#funktionen)
- [Screenshots](#screenshots)
- [Systemvoraussetzungen](#systemvoraussetzungen)
- [Installation](#installation)
- [Erste Schritte und Lizenzaktivierung](#erste-schritte-und-lizenzaktivierung)
- [Automatische Updates](#automatische-updates)
- [Umstieg von Version 1.x](#umstieg-von-version-1x)
- [Datenschutz und Datenspeicherung](#datenschutz-und-datenspeicherung)
- [Fehlerbehebung und häufige Fragen](#fehlerbehebung-und-häufige-fragen)
- [Support](#support)
- [Hersteller](#hersteller)

---

## Download

Wählen Sie die passende Datei für Ihr System. Die Links laden immer die neueste veröffentlichte Version.

| System | Datei | Hinweis |
|---|---|---|
| Windows 10 / 11, 64-Bit (Intel/AMD) | [Grubenberechnung_x64-setup.exe herunterladen](https://github.com/TTim-Creator/Grubenberechnung-Releases/releases/latest/download/Grubenberechnung_x64-setup.exe) | Installation ohne Administratorrechte |
| Windows 10 / 11 auf ARM-Prozessoren | [Grubenberechnung_arm64-setup.exe herunterladen](https://github.com/TTim-Creator/Grubenberechnung-Releases/releases/latest/download/Grubenberechnung_arm64-setup.exe) | Nur für Geräte mit ARM-Prozessor |
| macOS 11 oder neuer (Apple Silicon und Intel) | [Grubenberechnung_universal.dmg herunterladen](https://github.com/TTim-Creator/Grubenberechnung-Releases/releases/latest/download/Grubenberechnung_universal.dmg) | Eine Datei für beide Prozessorarten |
| Linux x86_64 (AppImage) | [Grubenberechnung_amd64.AppImage herunterladen](https://github.com/TTim-Creator/Grubenberechnung-Releases/releases/latest/download/Grubenberechnung_amd64.AppImage) | Ohne Installation lauffähig, mit automatischen Updates |
| Linux x86_64 (Debian, Ubuntu) | [Grubenberechnung_amd64.deb herunterladen](https://github.com/TTim-Creator/Grubenberechnung-Releases/releases/latest/download/Grubenberechnung_amd64.deb) | Installation per `apt`, Updates manuell |

Alternativ laden Sie die Dateien unter
**[Releases → Latest](https://github.com/TTim-Creator/Grubenberechnung-Releases/releases/latest)** herunter; dort liegen sie
zusätzlich mit Versionsnummer im Dateinamen. Ältere Versionen finden Sie unter
[Releases](https://github.com/TTim-Creator/Grubenberechnung-Releases/releases).

<details>
<summary>Weitere Dateien im Release und Prüfsummen</summary>

Die übrigen Dateien eines Releases (`.sig`, `.app.tar.gz`, `latest.json`, `latest.json.sig`) verwendet die automatische
Update-Funktion; Sie müssen sie nicht herunterladen. Die Datei `SHA256SUMS` enthält die SHA-256-Prüfsummen aller Dateien.
So prüfen Sie einen Download:

- **Windows** (PowerShell): `Get-FileHash .\Grubenberechnung_x64-setup.exe -Algorithm SHA256`
- **macOS** (Terminal): `shasum -a 256 Grubenberechnung_universal.dmg`
- **Linux** (Terminal, im Download-Ordner mit `SHA256SUMS`): `sha256sum --ignore-missing -c SHA256SUMS`

Der angezeigte Wert muss mit dem Eintrag in `SHA256SUMS` übereinstimmen.

</details>

---

## Funktionen

**Berechnen**
- B- und T-Faktor je Grube aus Breite und Tiefe, mit Live-Vorschau während der Eingabe
- Optionale Bezeichnung je Berechnung, nachträgliches Bearbeiten und Löschen
- Eingabe mit Komma oder Punkt (`1,5` und `1.5`), Anzeige mit deutschem Dezimalkomma
- Standardgrube und Faktor-Einheiten in den Einstellungen anpassbar
- Rechenergebnisse identisch zu Version 1.x, geprüft mit über 20 000 Vergleichsfällen

**Grubenfaktor-Rechner** (zweiter Reiter je Auftrag)
- Länge und Breite von bis zu sechs Gruben eingeben; Fläche, Rohfaktor und Grubenfaktor erscheinen sofort
- Vertragsgrundlage „TKNetz 9 - ab 2012“ (Normgrube 1,2 m², Schrittgröße 0,25 m², Faktorschritt 0,1) oder
  „Manuelle Eingabe“ mit eigenen Werten
- Zuordnung jeder Grube zu ihrer Faktorstufe, Gesamtzeile je Stufe und Summe aller Faktoren; Gruben oberhalb der
  höchsten Stufe werden weitergerechnet und in einer eigenen Spalte ausgewiesen
- Eingaben werden automatisch beim Auftrag gespeichert und sind in der Datensicherung enthalten;
  **Zurücksetzen** setzt nach einer Rückfrage alle Maße auf 0
- Der Grubenfaktor ist nicht Bestandteil des PDF-, Excel- und CSV-Exports

**Organisieren**
- Aufträge mit Name und Adresse anlegen, bearbeiten und löschen
- Je Auftrag Anzahl der Gruben, Summe B und Summe T auf einen Blick
- Suche über Aufträge und Bezeichnungen sowie Filter nach Zeitraum

**Weitergeben**
- PDF-Bericht je Auftrag mit Firmenname und optional Ihrem Logo, Summenzeile und Seitenzahlen
- Export als Excel-Datei (XLSX) mit Zahlenformaten und als CSV (kompatibel zu Version 1.x)

**Absichern**
- Tägliche automatische Datensicherung (die letzten 14 Sicherungen bleiben erhalten)
- Sicherung jederzeit exportieren und wiederherstellen
- Lokales Fehlerprotokoll; Fehlerbericht für den Support auf Knopfdruck, ohne automatisches Senden

**Darstellung**
- Dunkles Design mit wählbarer Akzentfarbe
- Firmenname in Seitenleiste, Auftragskopf und PDF-Bericht
- Kompakte Darstellung für schmale Fenster mit einklappbarer Auftragsliste

---

## Screenshots

<p align="center">
  <img src="docs/bilder/hauptansicht.png" width="860" alt="Hauptansicht von Grubenberechnung: links die Auftragsliste, rechts die Berechnungen des gewählten Auftrags mit Breite, Tiefe, B- und T-Faktor">
  <br>
  <sub>Hauptansicht: Auftragsliste und Berechnungen des gewählten Auftrags</sub>
</p>

<p align="center">
  <img src="docs/bilder/grubenfaktor.png" width="860" alt="Reiter Grubenfaktor eines Auftrags: Vertragsgrundlage TKNetz 9 - ab 2012 mit Normgrube, Schrittgröße und Faktorschritt, darunter die Tabelle mit Länge, Breite, Fläche, Rohfaktor, den Stufenspalten und dem Faktor je Grube sowie die Gesamtzeile">
  <br>
  <sub>Grubenfaktor-Rechner: Faktor je Grube nach Vertragsgrundlage, mit Stufenübersicht und Gesamtsumme</sub>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/bilder/berechnung-erfassen.png" width="420" alt="Eingabeformular für eine neue Berechnung mit den Feldern Breite, Tiefe und Bezeichnung sowie der Vorschau der Faktoren">
      <br>
      <sub>Neue Berechnung erfassen, mit Vorschau der Faktoren</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/bilder/einstellungen.png" width="420" alt="Einstellungen mit Firmenname, Logo, Akzentfarbe und Standardgrube">
      <br>
      <sub>Einstellungen: Firmenname, Logo, Akzentfarbe und Berechnungsparameter</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/bilder/lizenz-aktivieren.png" width="420" alt="Ansicht zur Lizenzaktivierung mit Eingabefeld für den Lizenzschlüssel und der Schaltfläche Aktivieren">
      <br>
      <sub>Lizenz aktivieren beim ersten Start</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/bilder/kompakt.png" width="420" alt="Kompakte Darstellung von Grubenberechnung in einem schmalen Fenster mit eingeklappter Auftragsliste">
      <br>
      <sub>Kompakte Darstellung für schmale Fenster</sub>
    </td>
  </tr>
</table>

---

## Systemvoraussetzungen

| | Windows | macOS | Linux |
|---|---|---|---|
| **Version** | Windows 10 oder Windows 11 | macOS 11 (Big Sur) oder neuer | x86_64-Distribution mit `libwebkit2gtk-4.1-0` und `libgtk-3-0` (z. B. Ubuntu 22.04 oder neuer) |
| **Prozessor** | x64 (Intel/AMD) oder ARM64 | Apple Silicon oder Intel | x86_64 |
| **Rechte** | keine Administratorrechte nötig | Schreibrechte für den Ordner *Programme* | für das `.deb`-Paket: `sudo` |
| **Laufzeit** | Microsoft Edge WebView2 (bei Bedarf richtet das Installationsprogramm sie ein) | enthalten | über die Paketabhängigkeiten |

Für alle Systeme gilt:
- **Lizenzschlüssel** für Grubenberechnung
- **Internetverbindung** für die Aktivierung, danach mindestens alle 7 Tage für die Lizenzprüfung sowie für Updates

---

## Installation

### Windows

1. `Grubenberechnung_x64-setup.exe` (bzw. `…_arm64-setup.exe`) herunterladen und per Doppelklick starten.
2. Den Anweisungen des Installationsprogramms folgen. Die Installation erfolgt für Ihr Benutzerkonto und benötigt keine
   Administratorrechte.
3. Grubenberechnung über das Startmenü starten.

> **Hinweis zu Microsoft Defender SmartScreen:** Die Installationsdateien sind derzeit nicht mit einem Code-Signing-Zertifikat
> signiert. Windows zeigt deshalb beim ersten Start möglicherweise den Hinweis „Der Computer wurde durch Windows geschützt“.
> Klicken Sie in diesem Fall auf **Weitere Informationen** und anschließend auf **Trotzdem ausführen**. Laden Sie die Datei
> ausschließlich über die oben genannte Release-Seite herunter; mit der Datei `SHA256SUMS` können Sie den Download zusätzlich prüfen.

### macOS

1. `Grubenberechnung_universal.dmg` herunterladen und öffnen.
2. **Grubenberechnung** in den Ordner **Programme** ziehen.
3. Grubenberechnung aus dem Ordner *Programme* starten.

> **Hinweis zu Gatekeeper:** Die App ist derzeit nicht von Apple notarisiert. Beim ersten Start meldet macOS daher, dass die App
> nicht überprüft werden kann. So öffnen Sie sie:
> - **macOS 11 bis 14:** Im Finder mit gedrückter Ctrl-Taste auf die App klicken (oder Rechtsklick), **Öffnen** wählen und im
>   folgenden Dialog erneut **Öffnen** bestätigen.
> - **macOS 15 und neuer:** Die Meldung mit **Fertig** schließen. Dann **Systemeinstellungen → Datenschutz & Sicherheit** öffnen,
>   ganz nach unten scrollen, bei Grubenberechnung **Dennoch öffnen** wählen und mit Passwort oder Touch ID bestätigen.
>   Die Schaltfläche erscheint nur etwa eine Stunde lang nach dem Startversuch; danach die App einfach erneut starten.
>
> Starten Sie die App immer aus dem Ordner *Programme*, nicht direkt aus dem geöffneten DMG-Fenster – sonst funktionieren
> die automatischen Updates nicht.
>
> Diese Bestätigung ist nur einmal erforderlich.

### Linux

**AppImage** (ohne Installation, mit automatischen Updates):

```bash
chmod +x Grubenberechnung_amd64.AppImage
./Grubenberechnung_amd64.AppImage
```

Legen Sie die Datei an einem dauerhaften Ort ab (z. B. in `~/Programme`), da Updates die Datei an derselben Stelle ersetzen.

**Debian-Paket** (Debian, Ubuntu und abgeleitete Distributionen):

```bash
sudo apt install ./Grubenberechnung_amd64.deb
```

`apt` installiert dabei die benötigten Systembibliotheken mit. Grubenberechnung erscheint anschließend im Anwendungsmenü.
Deinstallation: `sudo apt remove grubenberechnung`.

---

## Erste Schritte und Lizenzaktivierung

### Lizenz aktivieren

1. Grubenberechnung starten. Beim ersten Start erscheint die Ansicht **„Bitte aktiviere deine Lizenz“**.
2. Den **Lizenzschlüssel** im Format `XXXX-XXXX-XXXX-XXXX` eingeben und auf **Aktivieren** klicken.
   Für die Aktivierung ist eine Internetverbindung erforderlich.
3. Nach erfolgreicher Aktivierung öffnet sich die Hauptansicht.

### So funktioniert die Lizenz

- **Ein Computer pro Lizenzschlüssel.** Die Lizenz wird bei der Aktivierung an diesen Computer gebunden.
- **Regelmäßige Online-Prüfung.** Die Lizenz wird beim Start und während der Nutzung alle vier Stunden online geprüft.
- **Arbeiten ohne Internet.** Nach der letzten erfolgreichen Online-Prüfung können Sie bis zu **7 Tage** ohne
  Internetverbindung weiterarbeiten. Das genaue Datum sehen Sie unter **Einstellungen → Lizenz** bei *Offline gültig bis*.
  Danach erscheint der Hinweis „Online-Prüfung nötig“; sobald der Computer wieder online ist, genügt **Lizenz erneut prüfen**.
- **Störungen sperren nicht.** Ist der Lizenzserver vorübergehend nicht erreichbar, arbeiten Sie innerhalb der 7-Tage-Frist
  normal weiter. Gesperrt wird nur bei einer eindeutigen Rückmeldung des Lizenzservers, etwa wenn eine Lizenz widerrufen wurde.

### Lizenz auf einen neuen Computer umziehen

1. **Daten mitnehmen:** Auf dem bisherigen Computer unter **Einstellungen → Datensicherung** auf **Sicherung exportieren…**
   klicken und die Datei speichern. Tun Sie das vor der Abmeldung, denn danach ist Grubenberechnung auf diesem Computer gesperrt.
2. **Abmelden:** Unter **Einstellungen → Lizenz** auf **Lizenz von diesem PC abmelden…** klicken und mit **Abmelden** bestätigen.
3. **Neu aktivieren:** Auf dem neuen Computer Grubenberechnung installieren, denselben Lizenzschlüssel eingeben und die Sicherung
   unter **Einstellungen → Datensicherung → Sicherung importieren…** einlesen.

Eine Abmeldung ist **einmal pro Jahr** möglich. Unter **Einstellungen → Lizenz** sehen Sie, ab wann die nächste Abmeldung
möglich ist. Ist der bisherige Computer defekt oder nicht mehr verfügbar, wenden Sie sich an den [Support](#support).

### Erste Einrichtung

Unter **Einstellungen** hinterlegen Sie Ihren **Firmennamen** (erscheint in Seitenleiste, Auftragskopf und PDF-Bericht), Ihr
**Logo** für den PDF-Bericht (PNG oder JPEG, bis 2 MB), die **Akzentfarbe** sowie **Standardgrube** und **Faktor-Einheiten**.
Danach legen Sie mit **Neuer Auftrag** Ihren ersten Auftrag an und erfassen darin Ihre Berechnungen.

---

## Automatische Updates

Grubenberechnung prüft bei jedem Start, ob eine neue Version vorliegt. Ist das der Fall, erscheint der Hinweis
**„Update x.y.z verfügbar“** mit den Schaltflächen **Jetzt installieren** und **Später**.

- **Geprüfte Herkunft:** Vor der Installation werden sowohl die Versionsinformationen als auch die heruntergeladene Datei anhand
  einer digitalen Signatur geprüft. Ist eine Signatur ungültig, wird nichts installiert.
- **Sicherer Ablauf:** Schlägt eine Installation fehl, startet die bisherige Version weiter.
- **Ohne Internet:** Ist keine Verbindung möglich, startet Grubenberechnung ohne Verzögerung mit der installierten Version.
- **Erforderliche Updates:** Ist ein Update ausnahmsweise erforderlich, entfällt die Schaltfläche *Später*.

| Installationsart | Update |
|---|---|
| Windows (x64 und ARM64) | automatisch nach Bestätigung |
| macOS | automatisch nach Bestätigung, sofern die App in einem beschreibbaren Ordner liegt (z. B. *Programme*) |
| Linux AppImage | automatisch nach Bestätigung |
| Linux `.deb` | Hinweis mit Schaltfläche **Release-Seite öffnen**; das neue `.deb`-Paket installieren Sie wie oben beschrieben mit `apt` |

---

## Umstieg von Version 1.x

- **Einmal selbst herunterladen:** Version 1.x aktualisiert sich nicht automatisch auf 2.0. Laden Sie Version 2.0 einmalig über die
  [Download-Tabelle](#download) herunter; ab Version 2.0 erhalten Sie neue Versionen automatisch.
- **Installation:** Installieren Sie Version 2.0 mit dem Installationsprogramm für Ihr System. Unter Windows kann dabei eine
  Bestätigung der Benutzerkontensteuerung erscheinen, wenn Version 1.x systemweit installiert wurde.
- **Daten werden übernommen:** Beim ersten Start übernimmt Version 2.0 Ihre Aufträge, Berechnungen und Einstellungen automatisch.
  Ein Hinweis zeigt an, wie viele Aufträge und Berechnungen übernommen wurden.
- **Ihre bisherigen Daten bleiben unverändert:** Die Datenbank der Version 1.x wird nur gelesen. Zusätzlich legt Version 2.0
  vor der Übernahme eine Kopie im Sicherungsordner an.
- **Gespeicherte Ergebnisse bleiben erhalten:** Gespeicherte Faktoren werden unverändert übernommen.
- **Lizenzschlüssel einmal neu eingeben:** Geben Sie beim ersten Start Ihren bisherigen Lizenzschlüssel erneut ein. Dafür ist
  einmalig eine Internetverbindung erforderlich. Die Aktivierung der Version 1.x auf demselben Computer wird dabei abgelöst und
  zählt nicht als Umzug.

Arbeiten Sie nach dem Umstieg bitte nur noch mit Version 2.0. Daten, die Sie nach der Übernahme in Version 1.x erfassen, werden
nicht erneut übernommen; Grubenberechnung weist Sie in diesem Fall darauf hin.

---

## Datenschutz und Datenspeicherung

**Ihre Daten bleiben auf Ihrem Computer.** Aufträge, Berechnungen, Einstellungen, Logo, Sicherungen und Protokolle werden
ausschließlich lokal gespeichert:

| System | Datenordner |
|---|---|
| Windows | `%APPDATA%\com.grubenberechnung.app\` |
| macOS | `~/Library/Application Support/com.grubenberechnung.app/` |
| Linux | `~/.local/share/com.grubenberechnung.app/` |

Im Unterordner `backups` liegen die täglichen Sicherungen.

**Grubenberechnung stellt nur zwei Arten von Internetverbindungen her:**

1. **Lizenzprüfung** beim Lizenzdienst Keygen (`api.keygen.sh`). Übertragen werden ausschließlich:
   - Ihr Lizenzschlüssel,
   - eine Gerätekennung, die als nicht umkehrbarer Hashwert aus der Geräte-ID Ihres Betriebssystems berechnet wird
     (nicht der Name Ihres Computers),
   - die feste Gerätebezeichnung „Grubenberechnung PC“, der Name des Betriebssystems (Windows, macOS oder Linux), die
     Versionsnummer von Grubenberechnung sowie bei einer Aktivierung deren Anlass (Erstaktivierung, Umzug oder Ablösung der
     Version 1.x).
2. **Update-Prüfung** bei GitHub (`github.com` und die Download-Server von GitHub). Dabei werden nur die Versionsinformationen und
   gegebenenfalls die neue Installationsdatei abgerufen.

Wie bei jeder Internetverbindung ist für den jeweiligen Server die IP-Adresse Ihres Internetanschlusses sichtbar.
**Ihre Aufträge, Berechnungen und Firmendaten werden nicht übertragen.** Es gibt keine Nutzungsstatistik und keine Telemetrie.
Der Fehlerbericht wird nur lokal an einem von Ihnen gewählten Ort gespeichert; Ihr Lizenzschlüssel ist darin bis auf die ersten
vier Zeichen unkenntlich gemacht.

Firmennetzwerke: Erlauben Sie bei Bedarf HTTPS-Verbindungen zu `api.keygen.sh`, `github.com`,
`objects.githubusercontent.com` und `release-assets.githubusercontent.com`.

Weitere Informationen: [Datenschutzerklärung der Ordwin Systems UG (haftungsbeschränkt)](https://ordwin.net/datenschutz.html).

---

## Fehlerbehebung und häufige Fragen

<details>
<summary><b>Windows meldet „Der Computer wurde durch Windows geschützt“.</b></summary>

Die Installationsdateien sind derzeit nicht code-signiert. Klicken Sie auf **Weitere Informationen** und dann auf
**Trotzdem ausführen**. Details: [Installation unter Windows](#windows).

</details>

<details>
<summary><b>macOS meldet, dass die App nicht überprüft werden kann.</b></summary>

Öffnen Sie die App einmalig wie unter [Installation unter macOS](#macos) beschrieben. Falls das nicht möglich ist, können Sie
die Quarantäne-Markierung im Terminal entfernen:
`xattr -dr com.apple.quarantine /Applications/Grubenberechnung.app`

</details>

<details>
<summary><b>„Lizenz ist auf einem anderen PC aktiv. Dort abmelden oder Support kontaktieren.“</b></summary>

Ihr Lizenzschlüssel ist bereits auf einem anderen Computer aktiviert. Melden Sie die Lizenz dort unter
**Einstellungen → Lizenz → Lizenz von diesem PC abmelden…** ab und aktivieren Sie sie anschließend auf diesem Computer.
Ist der andere Computer nicht mehr verfügbar, wenden Sie sich an den [Support](#support).

</details>

<details>
<summary><b>„Online-Prüfung nötig“: Die Lizenz konnte seit mehr als 7 Tagen nicht online bestätigt werden.</b></summary>

Verbinden Sie den Computer mit dem Internet und klicken Sie auf **Lizenz erneut prüfen**. Ihre Daten sind davon nicht betroffen.

</details>

<details>
<summary><b>„Systemzeit prüfen“: Die Uhr dieses Computers wurde zurückgestellt.</b></summary>

Grubenberechnung hat eine zurückgestellte Systemuhr erkannt. Korrigieren Sie Datum und Uhrzeit (am besten automatische
Zeiteinstellung aktivieren) und klicken Sie auf **Lizenz erneut prüfen**. Dafür ist eine Internetverbindung erforderlich.

</details>

<details>
<summary><b>„Der Lizenzserver ist nicht erreichbar. Bitte Internetverbindung prüfen und erneut versuchen.“</b></summary>

Prüfen Sie Ihre Internetverbindung. In Firmennetzwerken muss die HTTPS-Verbindung zu `api.keygen.sh` erlaubt sein. Eine bereits
aktivierte Lizenz bleibt während einer Störung innerhalb der 7-Tage-Frist nutzbar; die Prüfung wird automatisch wiederholt.

</details>

<details>
<summary><b>„Die Lizenz kann nur einmal pro Jahr von einem PC abgemeldet werden.“</b></summary>

Die Abmeldung für einen Umzug ist einmal innerhalb von 365 Tagen möglich. Das Datum der nächsten möglichen Abmeldung steht unter
**Einstellungen → Lizenz**. Für einen dringenden Wechsel, etwa bei einem defekten Computer, wenden Sie sich an den
[Support](#support).

</details>

<details>
<summary><b>Wie berechnet der Grubenfaktor-Rechner den Faktor?</b></summary>

Aus Länge × Breite ergibt sich die Fläche in m². Daraus folgt der Rohfaktor:
*Rohfaktor = (Fläche − Normgrube) ÷ Schrittgröße × Faktorschritt + 1*. Der Faktor ist der Rohfaktor, aufgerundet auf die
nächste Stufe (mindestens 1). Beispiel mit „TKNetz 9 - ab 2012“: 2 m × 2 m = 4 m², Rohfaktor 2,12, Faktor 2,2.
Maße geben Sie in Metern ein; sie werden auf Millimeter gerundet, leere Felder zählen als 0.

</details>

<details>
<summary><b>Wie stelle ich einen früheren Datenstand wieder her?</b></summary>

Unter **Einstellungen → Datensicherung → Sicherung importieren…** wählen Sie eine Sicherungsdatei aus, entweder eine selbst
exportierte oder eine der täglichen Sicherungen im Ordner `backups` (siehe [Datenspeicherung](#datenschutz-und-datenspeicherung)).
Vor dem Import legt Grubenberechnung automatisch eine Sicherung des aktuellen Stands an. Ungültige Dateien werden abgelehnt,
Ihr aktueller Datenbestand bleibt dann unverändert.

</details>

---

## Support

Bei Fragen oder Problemen erreichen Sie den Support über die Website der Ordwin Systems UG (haftungsbeschränkt):
**[ordwin.net](https://ordwin.net)**.

Damit wir Ihnen schnell helfen können, fügen Sie Ihrer Anfrage bitte einen Fehlerbericht bei:
**Einstellungen → Support → Fehlerbericht speichern…** Der Bericht enthält Protokoll, Versionsnummer und Betriebssystem; Ihr
Lizenzschlüssel ist darin unkenntlich gemacht, und es wird nichts automatisch gesendet.

---

## Hersteller

<img src="docs/bilder/ordwin-logo.png" width="160" alt="Logo der Ordwin Systems UG (haftungsbeschränkt)">

Grubenberechnung wird entwickelt und vertrieben von der **Ordwin Systems UG (haftungsbeschränkt)**.

- Website: [ordwin.net](https://ordwin.net)
- Impressum: [ordwin.net/impressum.html](https://ordwin.net/impressum.html)
- Datenschutz: [ordwin.net/datenschutz.html](https://ordwin.net/datenschutz.html)

---

<p align="center">
  <sub>
    © 2026 Ordwin Systems UG (haftungsbeschränkt). Alle Rechte vorbehalten.<br>
    <a href="https://ordwin.net/impressum.html">Impressum</a> ·
    <a href="https://ordwin.net/datenschutz.html">Datenschutz</a> ·
    <a href="https://ordwin.net">ordwin.net</a>
  </sub>
</p>
