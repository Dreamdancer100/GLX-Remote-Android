🌍 Sprachen: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Remote Android

### Fernhilfe für Android-Handys und Tablets.

*Ein Helfer am PC sieht den Bildschirm deines Handys und bedient ihn mit der Maus.* ⚡

![Platform](https://img.shields.io/badge/Platform-Android-0078D6) ![License](https://img.shields.io/badge/License-Kostenlos-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Neueste Version: [Releases](../../releases/latest)  
👉 Shop und Lizenzen: [glx-tools.de](https://glx-tools.de/product/glx-remote-android-client/)

---

## 📖 Über GLX Remote Android

### Fernhilfe für Android-Handys

GLX Remote Android bringt Fernhilfe auf Android-Handys und -Tablets. Eine Vertrauensperson mit GLX Remote Windows am PC sieht den Bildschirm deines Handys und kann es bedienen, als hielte sie es selbst in der Hand. Ideal für Eltern und Großeltern, die bei einer App oder Einstellung nicht weiterkommen.

### Einfach verbinden

Du liest GLX-ID und Passwort in der App ab, gibst sie weiter und bestätigst die Verbindung am Handy. Das ist alles. Während der Sitzung könnt ihr chatten, und du kannst sie jederzeit beenden.

### Bedienung mit der Maus

Der Helfer tippt per Mausklick, öffnet mit Rechtsklick Kontextmenüs, geht mit der Zurück-Taste der Maus zurück und scrollt mit dem Mausrad. Die App läuft im Hoch- und Querformat und übernimmt das Design vom Programm des Helfers.

### Sicher und privat

Jede Verbindung braucht ID, Passwort und deine Bestätigung. Über das Internet läuft die Verbindung verschlüsselt über den GLX-Server, im selben Netz auch direkt. Die Bildschirmfreigabe nutzt die Android-Bildschirmaufnahme, die Steuerung läuft nur während einer von dir erlaubten Sitzung über die Android-Bedienungshilfen.

### Kostenlos

GLX Remote Android ist kostenlos und ohne Werbung, auf Deutsch und Englisch. Der Helfer nutzt GLX Remote Windows.

---

## 📸 Überblick & Screenshots

### 1️⃣ Startbildschirm mit GLX-ID und Passwort

<p align="center"><img src="screenshots/01.png" alt="Startbildschirm mit GLX-ID und Passwort" width="850"></p>

### 2️⃣ Sitzung mit Chat

<p align="center"><img src="screenshots/02.png" alt="Sitzung mit Chat" width="850"></p>

### 3️⃣ Verbindungsanfrage

<p align="center"><img src="screenshots/03.png" alt="Verbindungsanfrage" width="850"></p>

---

## ✨ Funktionen

- 🚀 **Hilfe am Handy aus der Ferne:** Der Helfer sieht deinen Handybildschirm am PC und löst Probleme mit Apps und Einstellungen.
- 🧩 **Maussteuerung:** Tippen per Klick, Rechtsklick für das Kontextmenü, Maus-Zurück-Taste für Zurück, Mausrad zum Blättern.
- ⚙️ **Einfache Verbindung:** GLX-ID und Passwort in der App, am Handy bestätigen, fertig.
- 🔒 **Chat:** Schreibe während der Sitzung mit deinem Helfer.
- 📂 **Jederzeit trennen:** Du behältst die Kontrolle und kannst die Hilfe jederzeit beenden.
- ⚡ **Sicher:** Jede Verbindung braucht ID, Passwort und deine Bestätigung; Internetverbindungen sind verschlüsselt.
- 🎨 **Datenschutz:** Die Steuerung läuft über die Android-Bedienungshilfe nur während einer von dir erlaubten Sitzung.
- 🌍 **Läuft auch auf älteren Geräten:** Ab Android 6 im Hoch- und Querformat; Mausgesten brauchen Android 7 oder neuer.
- 🛠️ **GLX-Design:** Übernimmt die Farben aus dem Design des Helfers, Deutsch und Englisch.
- 📊 **Kostenlos:** Keine Kosten, keine Werbung. Der Helfer nutzt GLX Remote Windows.

---

<!-- glx-inhalt:start -->
## 🔍 Was steckt drin

### 🔗 Wer steuert, wer empfängt

Gesteuert wird immer von **GLX Remote Windows** aus. Alle anderen Programme der Gruppe sind Empfänger: Sie zeigen eine GLX-ID und ein Passwort, fragen vor jeder Verbindung nach und lassen sich dann sehen und bedienen.

```mermaid
flowchart LR
    W["🖥️ GLX Remote Windows<br/>(Helfer)"]
    W -- steuert --> W2["🖥️ GLX Remote Windows<br/>auf einem anderen PC"]
    W -- steuert --> C["💻 GLX Remote Client<br/>(installiert)"]
    W -- steuert --> Q["⚡ GLX Remote Quick<br/>(ohne Installation)"]
    W -- steuert --> A["📱 GLX Remote Android<br/>(Handy, Tablet)"]
    W -- steuert --> T["📺 GLX Remote TV<br/>(Android TV, Google TV, Fire TV)"]
    G(["🌐 GLX-Server<br/>GLX Remote Vermittlung"]) -. reicht übers Internet durch .- W
```

| Programm | Gerät | Rolle |
|---|---|---|
| **GLX Remote Windows** | Windows 10 und 11 | **Steuert** andere Geräte und kann selbst Hilfe bekommen |
| **GLX Remote Client** | Windows | **Empfängt**, einmal installiert, wartet im Infobereich |
| **GLX Remote Quick** | Windows, eine einzelne EXE | **Empfängt**, ohne Installation, neues Passwort für jede Sitzung |
| **GLX Remote Android** | Android-Handy und Tablet ab Android 6 | **Empfängt**, Bild und Chat, Steuerung per Bedienungshilfe |
| **GLX Remote Android TV** (App „GLX Remote TV“) | Android TV, Google TV, Fire TV ab Android 6 | **Empfängt**, mit Fernbedienung im Sitzungsfenster des Helfers |
| GLX-Server (GLX Remote Vermittlung) | Server | Vermittelt Verbindungen übers Internet und reicht die Ende-zu-Ende verschlüsselten Daten nur durch |

- Im selben Netzwerk verbinden sich die Geräte **direkt**, übers Internet über den **GLX-Server**.
- GLX Remote Windows und GLX Remote Client lassen sich zusätzlich mit einer **GLX Cloud** verknüpfen. Verwalter der Cloud steuern den PC dann direkt im Webbrowser (zum Beispiel im GLX Browser, in Chrome, Edge oder Firefox).
- Installierte Version und Quick teilen sich auf einem PC dieselbe GLX-ID. Startet die installierte Version, beendet sie ein laufendes Quick. Startet Quick, während die installierte Version läuft, holt es deren Fenster nach vorn und schließt sich.

### 📱 Die App

| Bereich | Inhalt |
|---|---|
| **Hilfe bekommen** | Deine GLX-ID und dein Passwort groß, Knöpfe „Neues Passwort“ und „ID kopieren“, Schalter „Fernzugriff erlauben“, Anzeige „Mit GLX-Server verbunden“ oder „nur Heimnetz“ |
| **Steuerung erlauben** | Führt direkt in die Bedienungshilfen, dort „GLX Remote Steuerung“ einschalten. Zeigt danach „Steuerung ist eingeschaltet“. |
| **Benachrichtigungen erlauben** | ab Android 13, damit Anfragen auch im Hintergrund ankommen |
| **Mit dem Gerät starten** | GLX Remote ist nach dem Einschalten wieder erreichbar |
| **Laufende Sitzung** | „Verbunden mit …“, Trennen-Knopf, Chat mit den letzten 20 Nachrichten und Eingabefeld „Nachricht an den Helfer“ |

- Nachrichten des Helfers erscheinen zusätzlich **oben rechts über jeder App**.
- Läuft im Hoch- und Querformat, beim Drehen wird nichts abgeschnitten oder gestreckt.
- Übernimmt das **Design**, das der Helfer in GLX Remote Windows eingestellt hat (12 Designs: GLX Neon, Dunkel, Hell, Schwarz, Ozean, Wald, Abendrot, Rubin, Sand, Lavendel, Silbermuschel, Hoher Kontrast).
- Deutsch oder Englisch, je nach Gerätesprache.

### 🖱️ Was der Helfer am PC machen kann

- **Bildschirm sehen:** Android-Bildschirmaufnahme, Bildqualität Schnell, Mittel oder Hoch, 5, 10, 15, 20 oder 30 Bilder pro Sekunde (Standard 10). Dreht sich das Handy, dreht sich das Bild mit.
- **Mit der Maus bedienen:** Linksklick = Tippen, gedrückt halten = lange drücken, Ziehen = Wischen, Rechtsklick = Kontextmenü, Zurück-Taste der Maus = Zurück, Mausrad = Blättern, Umschalt + Mausrad = seitwärts blättern.
- **Leiste im Sitzungsfenster:** Zurück, Startseite, Apps (zuletzt benutzt), Tasten, Text, Anzeige, Ausschnitt, Chat, Optionen, Neu laden, Vollbild, Trennen.
- **14 Gerätetasten:** Benachrichtigungen, Schnelleinstellungen, Ausschalten-Menü, Bildschirmfoto auf dem Gerät, Lauter, Leiser, Ton aus/an, Wiedergabe/Pause, Nächster Titel, Vorheriger Titel, Stopp, Zuletzt benutzte Apps, Zurück, Startseite.
- **Text senden:** Text vom PC wird in das gerade ausgewählte Eingabefeld geschrieben, zum Beispiel in die Suche. Auch Tippen auf der PC-Tastatur geht, mit Umlauten.
- Der Helfer sieht, ob die Steuerung am Handy eingeschaltet ist.

| Android-Version | Was geht |
|---|---|
| ab Android 7 | Bild, Chat und volle Steuerung mit Gesten |
| Android 6 | Bild und Chat, Blättern; Gesten erlaubt Android erst ab Version 7 |

### 🔐 Verbindung und Sicherheit

- **GLX-ID** mit 9 Ziffern, bleibt auf dem Gerät gleich. **Passwort** mit 6 Zeichen ohne Verwechslungsgefahr, „Neues Passwort“ jederzeit.
- Jede Verbindung braucht GLX-ID, Passwort und deine **Bestätigung** (nach 60 Sekunden ohne Antwort abgelehnt). Danach fragt Android selbst noch einmal nach der Bildschirmfreigabe („Jetzt starten“).
- Nach **5 falschen Passwörtern** sind weitere Versuche **5 Minuten** gesperrt.
- Gleiches Protokoll wie GLX Remote für Windows: **Ende-zu-Ende-Verschlüsselung** mit ECDH P-256 und AES-GCM, Passwortnachweis per HMAC-SHA256. Im Heimnetz direkt, übers Internet über den GLX-Server (TLS, das Zertifikat bringt die App für Android 6 und 7 selbst mit).
- Die Steuerung läuft über die **Bedienungshilfe „GLX Remote Steuerung“**, nur während einer Sitzung, die du erlaubt hast. Kein Entwickler- oder Debugging-Modus nötig, GLX Remote liest keine Inhalte mit.
- Schalter **„Fernzugriff erlauben“**: aus = niemand kann sich verbinden.
- **Zurück** auf der Startseite fragt: ganz **Beenden** oder **Im Hintergrund** erreichbar bleiben.
<!-- glx-inhalt:end -->

---

## 🧩 Systemanforderungen

- Android 6 oder neuer (Mausgesten ab Android 7)
- Der Helfer braucht GLX Remote Windows

---

## 🧪 Testzeitraum & Lizenz

Kostenlos.

---

## 🔗 Mehr zu diesem Produkt

👉 [glx-tools.de](https://glx-tools.de/product/glx-remote-android-client/)  
Support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 Die GLX Programmfamilie

GLX Remote Android gehört zu diesen GLX Programmgruppen:

**GLX Remote** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-remote&type=repositories)
- [GLX Remote Windows](https://github.com/Dreamdancer100/GLX-Remote-Windows) – Fernwartung für Windows-PCs, Android-Handys und Android TV
- [GLX Remote Client](https://github.com/Dreamdancer100/GLX-Remote-Client) – kostenloser Empfänger für Fernhilfe unter Windows
- [GLX Remote Quick](https://github.com/Dreamdancer100/GLX-Remote-Quick) – portable Fernhilfe für Windows, ohne Installation
- [GLX macOS Remote Basis](https://github.com/Dreamdancer100/GLX-Remote-macOS) – Fernwartung vom Mac aus
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – kostenlose Mac-App, um Fernhilfe zu empfangen
- [GLX Remote Android TV](https://github.com/Dreamdancer100/GLX-Remote-Android-TV) – kostenlose Fernhilfe für Android TV und Google TV

🔎 [Alle GLX Programme auf GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 Lizenz

Copyright © 2026 GLX Tools – Gordon Lehmann. Alle Rechte vorbehalten.  
Dies ist proprietäre kommerzielle Software. Es wird keine Open-Source-Lizenz gewährt. Dieses Repository enthält nur Release-Downloads und Dokumentation; der Quelltext wird nicht veröffentlicht.

---

<div align="center">Mit ❤️ gemacht von **Dreamdancer100**</div>
