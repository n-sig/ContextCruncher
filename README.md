<div align="center">

<img src="assets/banner-de.png" alt="ContextCruncher. Bildschirm rein. Sauber in die KI." width="100%">

<br><br>

<a href="https://github.com/n-sig/ContextCruncher/releases/latest/download/ContextCruncher.exe"><img src="https://img.shields.io/badge/Herunterladen-ContextCruncher.exe-d7191f?style=for-the-badge&logo=windows11&logoColor=white" alt="ContextCruncher.exe herunterladen"></a>

<a href="https://github.com/n-sig/ContextCruncher/releases/latest"><img src="https://img.shields.io/github/v/release/n-sig/ContextCruncher?style=flat-square&label=Version&color=d7191f" alt="Neueste Version"></a>
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=flat-square&logo=windows11&logoColor=white" alt="Windows 10 und 11">
<img src="https://img.shields.io/badge/100%25-offline-2ea44f?style=flat-square" alt="100 % offline">
<img src="https://img.shields.io/badge/kein%20Konto%20%C2%B7%20keine%20Admin--Rechte-1f2328?style=flat-square" alt="Kein Konto, keine Admin-Rechte">
<img src="https://img.shields.io/badge/Sprachen-DE%20%C2%B7%20EN%20%C2%B7%20RU%20%C2%B7%20ES%20%C2%B7%20ZH-1f2328?style=flat-square" alt="Fünf Sprachen">

### Text, Bilder und ganze Webseiten von deinem Bildschirm. Sauber in ChatGPT, Claude & Co.

Passwörter, Schlüssel und persönliche Daten bleiben draußen. Alles passiert auf deinem PC.

</div>

---

## 🦖 Was Rex für dich tut

Eine KI kann nicht auf deinen Bildschirm schauen. Den Quest-Text im Spiel, die Fehlermeldung, die man nicht markieren kann, die lange Webseite oder den Ordner im Explorer musst du ihr erst bringen. Genau das macht **Rex**, der kleine T-Rex in deiner Taskleiste.

<table>
<tr>
<th width="33%">📸 Aufnehmen</th>
<th width="33%">🧽 Säubern</th>
<th width="33%">📋 Übergeben</th>
</tr>
<tr valign="top">
<td>

- **Text vom Bildschirm** lesen (OCR), auch aus Spielen, PDFs und Fehlerfenstern
- **Screenshots** von Bereich, Fenster oder ganzem Bildschirm, ein Fenster einfach per Klick
- **Lange Fenster** als ein Bild: Rex scrollt selbst, auch in Explorer und Einstellungen
- **Ganze Webseiten** mit der Browser-Erweiterung
- **Kopierte Dateien** als ein fertiger Textblock

</td>
<td>

- **Passwörter und API-Schlüssel** werden geschwärzt
- **Eigene Namen** (Familie, Adresse, Arzt) werden zu Pseudonymen
- **Log-Müll** wird gefaltet, Fehlerzeilen bleiben
- **Im Bild** schwärzen, verpixeln, zuschneiden

</td>
<td>

- **Sofort in der Zwischenablage**, bereit zum Einfügen, eine IBAN gleich ohne Leerzeichen
- **Ab in den Chat:** Bilder, Texte und Dateien im Korb sammeln und mit einem Klick ins Eingabefeld einfügen
- **Verlauf** mit Suche und angehefteten Einträgen, alles im **Rex-Panel** per Rechtsklick aufs Tray-Symbol
- **Webseiten in Teilen**, die eine KI lesen kann
- **PNG und PDF** mit einem Klick

</td>
</tr>
</table>

```mermaid
flowchart LR
    A["🖥️ Dein Bildschirm<br/>Text · Bilder · Webseiten · Dateien"] --> B["🦖 Rex säubert<br/>Schlüssel · Namen · Log-Müll"]
    B --> C["📋 Zwischenablage<br/>bereit für deinen KI-Chat"]
```

---

## 🎬 So sieht das aus

### Text lesen, den man nicht markieren kann

<img src="assets/demo-ocr.gif" alt="Bereich über einem Quest-Text markieren, der Text landet in der Zwischenablage und wird im Chat eingefügt" width="100%">

Bereich aufziehen, fertig. Der erkannte Text liegt sofort in der Zwischenablage. Das klappt mit allem, was auf dem Bildschirm steht: Spiele, Videos, Fehlermeldungen, gescannte PDFs. Die Texterkennung ist die von Windows und läuft offline.

### Ein Log säubern, bevor es in den Chat geht

<img src="assets/demo-clean.gif" alt="Terminal-Log mit Schlüssel kopieren, säubern, im Chat einfügen: der Schlüssel ist geschwärzt, Wiederholungen sind gefaltet" width="100%">

Kopieren, **Strg + Umschalt + F7** drücken, einfügen. Rex schwärzt Schlüssel und Passwörter, faltet wiederholte Zeilen und Bibliotheks-Stacktraces und sagt dir kurz, was er gemacht hat. Das Original bleibt im Verlauf.

### Alles mit einem Rechtsklick: das Rex-Panel

<img src="assets/panel.png" alt="Rex-Panel mit Kacheln für jede Aufnahme, den letzten Bildern, dem Verlauf mit Suche und dem Korb" width="360" align="right">

Ein **Rechtsklick** auf Rex öffnet das Panel direkt über der Taskleiste: Kacheln für jede Aufnahme, deine letzten Bilder (alle neun in einer Galerie), der Verlauf mit einem Suchfeld, das beim Tippen filtert, und unten der **Korb**.

**Ab in den Chat:** Mit **+** legst du Bilder und Texte in den Korb, oder du schaltest **Sammeln** ein, dann landet jede Aufnahme und jede Kopie darin, auch im Explorer kopierte Dateien. Dann **Einfügen** drücken und ins Eingabefeld deines Chats klicken: Rex fügt alles der Reihe nach ein, Bilder als Anhang, Texte als ein Block. Abgeschickt wird nichts, du tippst nur noch deine Frage. Der letzte Korb lässt sich zurückholen.

Der Linksklick auf Rex bleibt deine Sofort-Aktion, zum Beispiel ein Bildausschnitt.

<br clear="right">

### Einen Screenshot schwärzen

<img src="assets/demo-redact.gif" alt="Screenshot einer Kontoübersicht aufnehmen und im Editor die IBAN schwärzen" width="100%">

Nach dem Aufnehmen öffnet sich auf Wunsch der Editor: schwärzen, verpixeln, markieren, Text und Schrittnummern setzen, mit dem Spotlight hervorheben, zuschneiden. Erst dann landet das Bild in der Zwischenablage oder als Datei. Statt aufzuziehen kannst du auch einfach das Fenster unter der Maus anklicken, und die **Scroll-Aufnahme** nimmt ein langes Fenster als ein Bild auf.

### Ganze Webseiten (Browser-Erweiterung)

<table>
<tr>
<td width="32%" valign="top"><img src="assets/addon-popup.png" alt="Popup der Browser-Erweiterung" width="100%"></td>
<td width="68%" valign="top"><img src="assets/addon-viewer.png" alt="Viewer mit Teilen, Kopieren, PNG und PDF, eine Stelle ist geschwärzt" width="100%"></td>
</tr>
</table>

Lange Seiten kommen als Teile, die eine Chat-KI lesen kann, auch Seiten mit eigenem Scroll-Bereich wie Chats oder Dokumentationen. Jeden Teil kopierst du mit einem Klick, vorher kannst du Stellen schwärzen, verpixeln oder zuschneiden. Dazu Text extrahieren (mit geschwärzten Schlüsseln), PNG und PDF.

### Eigene Namen schützen

<img src="assets/demo-pseudo.gif" alt="Eine Nachricht mit echten Namen wird pseudonymisiert: Namen werden zu Person_A und Arzt_1, die E-Mail wird zu einem Platzhalter" width="100%">

Lege in den Einstellungen deine Liste an (z. B. `Max Mustermann -> Person_A`). **Zwischenablage pseudonymisieren** tauscht deine Namen gegen Pseudonyme und E-Mail, IBAN oder Telefonnummer gegen Platzhalter. **Echte Namen wiederherstellen** setzt sie in der Antwort der KI wieder ein. Die Liste liegt verschlüsselt auf deinem PC.

---

## ⌨️ Tastenkürzel

| Kürzel | Was passiert |
|---|---|
| **Strg + Umschalt + Einfg** | Bereich markieren, Text erkennen |
| **Strg + Umschalt + F9** | Text vom ganzen Bildschirm |
| **Strg + Umschalt + F11** | Bildausschnitt aufnehmen |
| **Strg + Umschalt + F10** | Aktives Fenster als Bild |
| **Strg + Umschalt + F7** | Zwischenablage säubern |
| **Strg + Umschalt + L** | Verlauf durchsuchen |
| **Strg + Umschalt + Bild ↑ / ↓** | Im Verlauf blättern |
| **Druck** (optional) | Übernimmt die Druck-Taste für Screenshots |

Alle Kürzel lassen sich in den Einstellungen ändern, auch auf die Seitentasten der Maus. Die Standard-Kürzel sind so gewählt, dass sie mitten im Spiel nicht aus Versehen auslösen. Eine Übersicht zeigt der **Hotkey-Spickzettel** in den Einstellungen unter **Über**. Die Verlaufssuche (**Strg + Umschalt + L**) gibt es auch im Rex-Panel.

In der Browser-Erweiterung: **Alt + Umschalt + F** nimmt die ganze Seite auf.

---

## 🔒 Was deinen PC verlässt: nichts

| | |
|---|---|
| 🌐 **Kein Netzwerk** | Das Programm und die Erweiterung senden nichts ins Internet. Keine Cloud, keine Telemetrie, keine automatischen Updates. |
| 👤 **Kein Konto** | Keine Anmeldung, kein Schlüssel, keine Administrator-Rechte. |
| 🧠 **Verlauf nur im Arbeitsspeicher** | Beim Beenden ist er weg. Gespeichert werden nur angeheftete Einträge und deine Namensliste, beide mit Windows verschlüsselt. |
| 🧩 **Erweiterung ohne Seitenzugriff** | Sie liest keine Webseiten im Hintergrund. Aktiv wird sie nur in dem Tab, in dem du auf ihr Symbol klickst oder ihr Kürzel drückst. |

Zusammenfassen und Umschreiben macht dein KI-Chat. ContextCruncher sorgt nur dafür, dass das Richtige sauber dort ankommt.

---

## ⬇️ Herunterladen und starten

1. Herunterladen, eins von beiden (die Links zeigen immer auf die neueste Version):
   - **[Installer (empfohlen)](https://github.com/n-sig/ContextCruncher/releases/latest/download/ContextCruncher-Setup.exe)**: installiert Rex nur für dich, ohne Admin-Rechte, mit Startmenü-Eintrag und Deinstallation. Vor dem Start wird nichts entpackt.
   - **[Portable exe](https://github.com/n-sig/ContextCruncher/releases/latest/download/ContextCruncher.exe)**: eine einzige Datei, nichts zu installieren. In einen eigenen Ordner legen, z. B. `C:\ContextCruncher\`.
2. Den Installer ausführen oder die exe per Doppelklick starten.
3. Rex erscheint unten rechts in der Taskleiste (eventuell unter dem kleinen Pfeil **^**). Ein **Rechtsklick** öffnet das Rex-Panel mit allen Funktionen. Beim ersten Start begrüßt dich ein kurzes Willkommensfenster.

Für ein Update führst du den neuen Installer aus (er bittet dich, Rex vorher zu beenden) oder ersetzt die portable exe durch die neue. **Beenden:** Rechtsklick auf Rex, dann **Beenden**.

<details>
<summary><b>⚠️ Windows zeigt eine blaue Warnung („Der Computer wurde durch Windows geschützt“)</b></summary>

<br>

Das Programm ist nicht kostenpflichtig signiert, deshalb kennt Windows den Herausgeber nicht. Das ist bei kleinen Programmen normal und kein Virus.

1. Im blauen Fenster auf **Weitere Informationen** klicken.
2. Unten erscheint **Trotzdem ausführen**. Darauf klicken.

Bei derselben Version kommt die Warnung danach nicht mehr. Blockiert der Browser oder Virenscanner den Download, ist das ein Fehlalarm. Du kannst den Download dort als Ausnahme erlauben.

</details>

<details>
<summary><b>🌐 Browser-Erweiterung installieren (optional)</b></summary>

<br>

Im Release liegt zusätzlich **`browser_extension.zip`**. Sie funktioniert in Chrome, Edge, Brave und Firefox ab Version 126. Für die normale Nutzung brauchst du nur die `.exe`.

**Chrome, Edge, Brave**

1. `browser_extension.zip` entpacken (Rechtsklick, **Alle extrahieren…**). Du bekommst einen Ordner `browser_extension` mit der Datei `manifest.json`.
2. In die Adresszeile `chrome://extensions` eingeben (Edge: `edge://extensions`, Brave: `brave://extensions`).
3. Oben rechts den **Entwicklermodus** einschalten.
4. **Entpackte Erweiterung laden** klicken und den Ordner `browser_extension` wählen, in dem `manifest.json` direkt liegt.

**Tipp:** Lege den Ordner direkt neben die `ContextCruncher.exe`. Dann findet ihn auch der Knopf „AddOn-Ordner öffnen“ in den Einstellungen.

```
Dein Ordner\
  ├── ContextCruncher.exe
  └── browser_extension\
      └── manifest.json
```

**Firefox:** `about:debugging#/runtime/this-firefox` öffnen, **Temporäres Add-on laden…** klicken und die `manifest.json` wählen. Firefox vergisst das beim Neustart, dann einfach wiederholen.

Wirkt **Alt + Umschalt + F** nicht, hat dein Browser die Taste schon vergeben. Eigene Tasten legst du unter `chrome://extensions/shortcuts` fest (Brave: `brave://extensions/shortcuts`, Edge: `edge://extensions/shortcuts`).

</details>

---

## ❓ Häufige Fragen

<details>
<summary><b>Kostet ContextCruncher etwas?</b></summary>
<br>
Nein. Es gibt kein Abo, keine Werbung und kein Konto.
</details>

<details>
<summary><b>Brauche ich Internet oder einen KI-Schlüssel?</b></summary>
<br>
Nein. ContextCruncher arbeitet komplett offline. Du fügst das Ergebnis selbst in deinen KI-Chat ein, egal welchen.
</details>

<details>
<summary><b>Speichert das Programm, was ich kopiere?</b></summary>
<br>
Der Verlauf liegt nur im Arbeitsspeicher und ist nach dem Beenden weg. Auf der Festplatte landen nur Einträge, die du selbst anheftest (verschlüsselt), deine Namensliste (verschlüsselt), die Einstellungen und Screenshots, die du speichern lässt. Das Protokoll enthält nie Inhalte aus der Zwischenablage.
</details>

<details>
<summary><b>Wie zuverlässig ist das Schwärzen?</b></summary>
<br>
Rex erkennt viele bekannte Schlüsselformate, Werte mit Namen wie <code>password</code> oder <code>token</code> und zufällig aussehende Zeichenketten. Das fängt viel ab, aber nicht alles. Schau kurz drüber, bevor du etwas teilst. Im Bild ist Schwärzen sicherer als Verpixeln, besonders bei kleiner Schrift.
</details>

<details>
<summary><b>Die Texterkennung liest eine Sprache schlecht.</b></summary>
<br>
ContextCruncher nutzt die Texterkennung von Windows. Sie liest die Sprachen, deren Sprachpaket installiert ist (Windows-Einstellungen, Zeit und Sprache, Sprache und Region).
</details>

<details>
<summary><b>Wie werde ich ContextCruncher wieder los?</b></summary>
<br>
Installer: in den Windows-Einstellungen unter <b>Apps</b> ContextCruncher deinstallieren. Portable exe: Rechtsklick auf Rex, <b>Beenden</b>, dann die <code>.exe</code> löschen. Die Einstellungen bleiben in beiden Fällen erhalten. Wer auch die Einstellungen entfernen will, löscht den Ordner <code>%APPDATA%\ContextCruncher</code>. Falls du die Druck-Taste übernommen hattest, schalte das vorher in den Einstellungen aus.
</details>

---

## 💻 Voraussetzungen

- Windows 10 (ab Version 1903) oder Windows 11
- Für die Texterkennung: das Windows-Sprachpaket der Sprache, die du lesen willst
- Für die Erweiterung: Chrome, Edge, Brave oder Firefox ab 126

---

<div align="center">

<img src="assets/rex.gif" alt="Rex kaut" width="96">

**Rex kaut, du fügst ein.**

<sub>Hier gibt es nur das fertige Programm. Der Quellcode ist privat. · <a href="https://github.com/n-sig/ContextCruncher/releases">Alle Versionen und Änderungen</a></sub>

</div>
