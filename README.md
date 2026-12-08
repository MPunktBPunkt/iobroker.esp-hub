# iobroker.esp-hub

![Version](https://img.shields.io/badge/version-0.5.15-blue)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

> **ESP32 & ESP8266 Hub** für ioBroker — zentrale Verwaltung, USB-Programmierung und Kompilierung direkt im Browser.


`MPunktBPunkt ESP32 · PLATFORM`

---

## Features

- 📡 **Geräteverwaltung** — ESP32/ESP8266 registrieren sich per Heartbeat, Status als ioBroker-States
- 🔌 **USB-Programmierung** — esptool.py wird automatisch installiert, ESP erkennen + direkt flashen
- 💻 **Serieller Monitor** — Live-Debug-Ausgabe vom ESP direkt im Browser
- ⚙️ **Compiler** — arduino-cli + PlatformIO: Sketch oder `platformio.ini`-Projekt → `.bin`
- 🚀 **OTA-Updates** — Firmware per WLAN auf laufende ESPs verteilen
- 🧩 **ioBroker States** — IP, Version, RSSI, Uptime, Heap, IO-Werte pro Gerät

---

## Referenz-Hardware

Boards, mit denen die ESP-Hub-Familie entwickelt und getestet wird:

### ESP32 D1 Mini (WEMOS)

| Oben | Unten |
|:---:|:---:|
| <img src="docs/hardware/esp32-d1-mini-top.jpg" width="340" alt="ESP32 D1 Mini – Oberseite"> | <img src="docs/hardware/esp32-d1-mini-bottom.jpg" width="340" alt="ESP32 D1 Mini – Unterseite"> |

Standard für `esp-hub-base`, [esp32.MeterMaster](https://github.com/MPunktBPunkt/esp32.MeterMaster), `io-control`, `communicator`, [esp32.rfmonitor](https://github.com/MPunktBPunkt/esp32.rfmonitor) u. a.

### ESP32-S3

| Oben | Unten |
|:---:|:---:|
| <img src="docs/hardware/esp32-s3-top.jpg" width="340" alt="ESP32-S3 – Oberseite"> | <img src="docs/hardware/esp32-s3-bottom.jpg" width="340" alt="ESP32-S3 – Unterseite"> |

Für `.esp32s3`-Firmwares — USB-Port mit **COM**-Beschriftung, vor dem Flash kurz **RST**.

### NodeMCU (ESP8266)

| Oben | Unten |
|:---:|:---:|
| <img src="docs/hardware/nodemcu-top.jpg" width="340" alt="NodeMCU – Oberseite"> | <img src="docs/hardware/nodemcu-bottom.jpg" width="340" alt="NodeMCU – Unterseite"> |

ESP8266-Unterstützung im Hub; abgeleitete Firmwares teils mit Anpassungen.

---

## Quickstart

### Adapter installieren

```bash
iobroker url https://github.com/MPunktBPunkt/iobroker.esp-hub
iobroker add esp-hub
iobroker start esp-hub
```

### Adapter aktualisieren

```bash
iobroker url https://github.com/MPunktBPunkt/iobroker.esp-hub
iobroker restart esp-hub
```

Web-UI: `http://<ioBroker-IP>:8093`

---

## Web Interface

Live adapter dashboard (Geräte / OTA / Compile / Logs). Lab capture via Playwright — see [ESP32.esp-hub screenshot tools](https://github.com/MPunktBPunkt/ESP32.esp-hub/tree/main/tools/screenshots).

![ESP-Hub dashboard](docs/screenshots/dashboard.png)

---

## Konfiguration

| Parameter | Standard | Beschreibung |
|---|---|---|
| Web-UI Port | `8093` | HTTP-Port für Web-Interface + ESP-API |
| Adapter-Host | `192.168.178.1` | IP des ioBroker-Hosts für OTA-URLs |
| Heartbeat-Intervall | `30` | Sekunden zwischen ESP-Heartbeats |

---

## Web-Dashboard

| Tab | Inhalt |
|---|---|
| 📡 Geräte | Alle ESPs mit Chip-Badge, Flash-Balken, Pinout-Panel, OTA-Push |
| 🔌 Programmieren | ESP erkennen, USB-Flash, Serieller Monitor |
| ⚙️ Kompilieren | arduino-cli / PlatformIO, Chip-Varianten, Sketch oder PIO → `.bin` |
| 📋 Logs | Adapter-Logs mit Filter und Export |
| 🔧 System | Firmware hochladen, Versionsprüfung, Self-Update |

---

## ESP-Firmware (esp32.EspHub)

Die Standard-Firmware `esp-hub-base` wird direkt mit dem Adapter mitgeliefert und erscheint automatisch im Firmware-Dropdown. Für den Wemos D1 Mini ESP32 ist eine vorkompilierte .bin enthalten — einfach USB anschließen und flashen.

### Firmware-Dateinamen

Einheitliches Schema (Chip-Familie am Ende):

```
{name}.{version}.{family}.bin
```

| Familie | Beispiel |
|---|---|
| `esp32` | `esp-hub-base.1.11.1.esp32.bin` (D1 Mini ESP32 u.ä.) |
| `esp32s3` | `esp-hub-base.1.11.1.esp32s3.bin` |

Kompilieren benennt die `.bin` automatisch so:

- **Arduino:** `name` = Sketch (oder Override), `version` = `#define FW_VERSION`, `family` = Board-Dropdown (FQBN)
- **PlatformIO:** `name` = Projektordner (ohne `esp32.`-Prefix), `version` = `-DFW_VERSION`, `family` = `board = …` im Env; Env-Namen mit `usb`/`ota` → Extra-Segment

Flash und OTA prüfen die Familie gegen den Chip — S3-Firmware lässt sich nicht auf einen klassischen ESP32 schreiben (und umgekehrt).

### Gebündelte Firmwares (`firmware/`)

| Projekt | Version | Dateien |
|---------|---------|---------|
| esp-hub-base | 1.12.0 | `esp-hub-base.1.12.0.esp32.bin` / `.esp32s3.bin` |
| esp32.wireguard | 0.4.9 | `wireguard.0.4.9.esp32.bin` / `.esp32s3.bin` |
| esp32.rfmonitor | 1.10.5 | `rfmonitor.1.10.5.esp32.bin` / `.esp32s3.bin` |
| esp32.network | 1.7.0 | `network.1.7.0.esp32.bin` / `.esp32s3.bin` |
| esp32.io-control | 1.7.0 | `io-control.1.7.0.esp32.bin` / `.esp32s3.bin` |
| esp32.webradio | 2.5.0 | `webradio.2.5.0.esp32.bin` / `.esp32s3.bin` |
| esp32.communicator | 1.9.0 | `communicator.1.9.0.esp32.bin` / `.esp32s3.bin` |
| esp32.MeterMaster | 0.5.0 | `metermaster.0.5.0.esp32.bin` |
| esp32.heartrate | 0.3.3 | `heartrate.0.3.3.esp32.bin` / `.esp32s3.bin` |
| esp32.ftmsprobe | 0.1.5 | `ftmsprobe.0.1.5.esp32.bin` / `.esp32s3.bin` |
| esp32.ergo | 0.3.26-dev | `ergo.0.3.26-dev.esp32s3.bin` |
| esp32.pidrive | 0.4.42-dev / 0.4.31-dev | `pidrive.0.4.42-dev.ota.esp32s3.bin` (OTA) / `pidrive.0.4.31-dev.usb.esp32s3.bin` (Flash @0x0) |
| hu-probe | 0.3.19 | `hu-probe.0.3.19.esp32s3.bin` |
| esp-iq | 0.4.2 | `esp-iq.0.4.2.esp32s3.bin` |
| esp32.bt-analyzer | 0.3.20 | `bt-hci-agent.0.3.20.esp32.bin` |

Projektübersicht und Portal-SSIDs: [ESP32.esp-hub](https://github.com/MPunktBPunkt/ESP32.esp-hub).

### Eigene Firmware kompilieren

**Arduino Sketch**

1. **Kompilieren-Tab** → `+ ESP32 Board-Paket` installieren (danach ungenutzte Chip-Varianten löschen)
2. `.ino` per Drag & Drop hochladen
3. Board wählen (bestimmt `.esp32` / `.esp32s3` / …) → Vorschau prüfen → **Sketch kompilieren**
4. WiFiManager + ArduinoJson werden beim Compile automatisch sichergestellt
5. `.bin` erscheint als `{name}.{version}.{family}.bin` im Programmieren-Tab

**PlatformIO**

1. PlatformIO auf dem Hub-Host installieren (Button im Tab) oder `pio` im PATH — der Button prüft vorher `python3-venv`/`pip`/`curl` und versucht fehlende Pakete per `sudo -n apt-get` nachzuziehen
2. **Lokaler Ordner** auf dem ioBroker-Host (Allowlist: `$HOME`, `/opt`, `/home/iobroker`, `/tmp/iobroker-esphub-pio`) **oder** öffentliche GitHub-URL (`…/tree/branch/subdir`)
3. **Envs laden** → Env wählen → **PlatformIO bauen**
4. Artifact: `.pio/build/<env>/firmware.bin` → umbenannt nach Schema (inkl. optional `.usb.` / `.ota.`)

### Partition Scheme (Speicheraufteilung)

Für den ESP32-S3 WROOM-1 (4MB Flash) empfiehlt sich **Minimal SPIFFS**:

| Schema | APP | OTA | Empfehlung |
|---|---|---|---|
| Default 4MB with spiffs | 1.2MB | ✅ | ❌ zu eng (89% belegt) |
| **Minimal SPIFFS** | **1.9MB** | ✅ | ✅ **empfohlen** (~57% belegt) |
| No OTA (2MB APP) | 2MB | ❌ | ⚠️ kein OTA möglich |
| Huge APP | 3MB | ❌ | ⚠️ kein OTA möglich |

Die 8M/16M/32M-Schemata erfordern Boards mit entsprechend größerem Flash-Chip — nicht für WROOM-1 (4MB) geeignet.

### Bibliotheken

Arduino-Hub-Basis: **WiFiManager**, **ArduinoJson** (automatisch beim Sketch-Compile).  
Weitere Arduino-Libs: lokal per `arduino-cli lib install …`.  
PlatformIO: Abhängigkeiten über `lib_deps` in `platformio.ini` (kein globaler Lib-Manager im Hub).

### Erststart ESP

1. Flash-Tab → Port wählen → `esp-hub-base.bin` → ⚡ Flashen
2. **Serieller Monitor** verbinden (115200 Baud) → Debug-Output sehen
3. ESP startet WLAN-Hotspot **"ESP-Hub-Setup"**
4. Mit Hotspot verbinden → WLAN + Hub-IP eingeben
5. ESP erscheint im Geräte-Tab

> **WLAN zurücksetzen:** BOOT-Taste beim Einschalten 3 Sekunden halten

> **Web-UI am ESP:** Nach dem Flashen erreichbar unter `http://<ESP-IP>/` — Status + OTA-Tab

> **ESP32-S3:** Rechten USB-Port (mit **COM**-Beschriftung) verwenden. RST-Taste kurz drücken bevor du auf Flashen klickst — der S3 muss manuell in den Flash-Modus.

---

## USB-Durchreichung (LXC / Proxmox)

In `/etc/pve/lxc/<ID>.conf` ergänzen:
```
lxc.cgroup2.devices.allow: c 188:* rwm
lxc.mount.entry: /dev/ttyUSB0 dev/ttyUSB0 none bind,optional,create=file
```

udev-Regel auf Proxmox-Host (`/etc/udev/rules.d/99-usb-serial.rules`):
```
SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", MODE="0666"
SUBSYSTEM=="tty", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", MODE="0666"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", MODE="0666"
```

```bash
udevadm control --reload-rules && udevadm trigger
pct restart <ID>
```

---

## ioBroker States

```
esp-hub.0
├── info.connection          boolean  Adapter aktiv
├── info.deviceCount         number   Anzahl Geräte
└── devices.<MAC>/
    ├── name                 string   Gerätename (schreibbar)
    ├── ip                   string   IP-Adresse
    ├── mac                  string   MAC-Adresse
    ├── hwType               string   esp32 / esp8266
    ├── version              string   Firmware-Version
    ├── rssi                 number   WLAN-Signal (dBm)
    ├── uptime               number   Uptime (Sekunden)
    ├── freeHeap             number   Freier Heap (Bytes)
    ├── freeSketch           number   Freier OTA-Flash (Bytes)
    ├── freePsram            number   Freier PSRAM (Bytes, optional)
    ├── psramSize            number   PSRAM Gesamt (Bytes, optional)
    ├── lastSeen             number   Timestamp letzter Heartbeat
    ├── online               boolean  < 120s seit lastSeen
    ├── ios                  string   IO-Werte als JSON
    ├── otaUrl               string   OTA-URL (schreibbar)
    ├── lastSessionExport    string   Letzter HR-Session-Export (JSON)
    └── lastSessionExportAt  number   Zeitpunkt letzter Session-Export
```

---

## ESP-API

```
POST /api/register         Heartbeat {mac, name, hwType, version, ip, rssi, uptime, freeHeap, freeSketch, freePsram?, psramSize?, ios}
POST /api/session-export   Heart-Rate Session-Export (JSON-Body vom ESP) → lastSessionExport*
GET  /api/ota/check        OTA-Abfrage ?mac=XXX → {update:bool, url?}
GET  /firmware/*.bin       Firmware-Binary ausliefern
```

---


## Technical Evidence

Investigation, validation and evidence:
[MPunktBPunkt/technology-audit — iobroker-esp-hub](https://github.com/MPunktBPunkt/technology-audit/tree/main/projects/iobroker-esp-hub).

The audit holds facts, lab evidence, limits, procedures and open questions.

## Releases

Version history: [GitHub Releases](https://github.com/MPunktBPunkt/iobroker.esp-hub/releases).

Current version: **0.5.15**

## Changelog (Archiv)

Aktuelle Versionen: [GitHub Releases](https://github.com/MPunktBPunkt/iobroker.esp-hub/releases). Kurzer Auszug historischer Notizen:


### 0.5.14
- PlatformIO-/esptool-Install: Preflight für `python3-venv` / `pip` / `curl`, Nachziehen per `sudo -n apt-get` wenn möglich

### 0.5.13
- Kompilieren: PlatformIO-Builds (Pfad/GitHub), Firmware-Namen `name.version.family.bin`, PSRAM-Board, freePsram; PIO optional per Button

### 0.5.12
- Gebündelte Firmware: heartrate **0.3.2** (Advertising bleibt für 2. Client nach Ergo-Connect)

### 0.5.11
- Gebündelte Firmware: ftmsprobe **0.1.4** (esp32 / esp32s3)

### 0.5.10
- Gebündelte Firmware: heartrate **0.3.1** (HR-Relay auf S3, Hub-Name-Sync)

### 0.5.9
- Gerätename aus Heartbeat übernehmen (Web-UI-Umbenennung am ESP erreicht den Hub)
- `POST /api/session-export` für esp32.heartrate (States `lastSessionExport` / `lastSessionExportAt`)
- Gebündelte Firmware: heartrate **0.2.16** (esp32 / esp32s3)

### 0.5.8
- WebRTC-Signaling (`POST/GET /api/webrtc`) + CORS für Communicator Browser-Anrufe
- Communicator 1.6.0: Audio/Video im Browser, Klingeln weiter über ESP-NOW

### 0.5.7
- Nur echte USB-Character-Devices listen (keine LXC-Platzhalter)

### 0.5.6
- Hinweis bei fehlenden USB-Ports (Passthrough) + by-id Scan

### 0.5.5
- esptool Auto-Bereitstellung (Arduino-Bundle / User-venv) + Install-Button

### 0.5.4
- Gebündelte Firmwares: communicator 1.5.0, io-control 1.3.3, network 1.6.6, webradio 2.3.0

### 0.5.3
- Sicherheit: Flash/OTA nur bei passender Chip-Familie (kein S3-Bin auf D1 Mini)
- Einheitliche Firmware-Namen: `{name}.{version}.{family}.bin` (`esp32` / `esp32s3` / …)
- Gebündelte Firmware im Repo entsprechend umbenannt

### 0.5.2
- Fix: Espressif/ESP8266 Board-URLs werden bei jedem Start gesetzt (Chip-Varianten wieder installierbar)
- Neu: Button „Fehlende wiederherstellen“ im Chip-Manager
- Board-Install führt vorher `core update-index` aus
- Näher am offiziellen Adapter-Template (`files`, Tests, CI, `licenseInformation`, `extIcon`, `readme`)

### 0.4.6
- Bugfix: ESP32-S3 FQBN vereinfacht (nur PartitionScheme=min_spiffs)

### 0.4.3 - 0.4.5
- Bugfix-Serie: FQBN-Parsing, Sanitization, spawn-Array-Args

### 0.4.2
- Fix: OTA-URL nutzt echte Server-IP aus ESP-Verbindung (nicht Config)

### 0.4.1
- Bugfix: JS SyntaxError in Geraetekarte

### 0.4.0
- Neu: Chip-Typ (ESP32-S3/ESP32/ESP8266) im Dashboard-Badge
- Neu: Freier Flash-Speicher als Fortschrittsbalken in Geraetekarte
- Neu: Aufklappbares Pinout-Panel pro Geraet
- Fix: Delete-Button immer sichtbar
- Firmware v1.4.0: chipModel + freeSketch im Heartbeat

### Firmware v1.7.0
- Fix: PROGMEM-Strings global (verhindert Compilerfehler)
- Sketch-Name: esp_hub_base.ino (keine Bindestriche)

### Firmware v1.6.0
- Neu: SSE Live-Updates statt Seiten-Reload
- Neu: /api/status JSON-Endpoint

### Firmware v1.5.0
- Neu: Web-UI direkt am ESP (Port 80) mit Status + OTA-Tab

### 0.3.6
- Fix: Partition min_spiffs fuer ESP32-S3 und D1 Mini (~57% statt 89% Flash-Auslastung)
- Neu: ESP32-S3 USB-Hinweis im Programmieren-Tab

### 0.3.5
- Neu: ESP32-S3 WROOM-1 (4MB) mit korrekter FQBN im Board-Dropdown
- Neu: CH343-Treiber-Hinweis

### 0.3.4
- Bugfix: JS-Fehler in Event-Handlern behoben

### 0.3.1
- Neu: Bibliotheks-Manager — 6 Kategorien, 20+ Bibliotheken mit Checkboxen (Display, Sensoren, LED, Energie...)
- Neu: Alle/Keine/Standard Auswahlbuttons

### 0.3.0
- Neu: Serieller Monitor im Programmieren-Tab — Live-Debug-Ausgabe vom ESP
- Neu: Bibliotheken-Button (WiFiManager + ArduinoJson)
- Fix: ANSI-Farbcodes aus Compiler-Ausgabe gefiltert

### 0.2.8
- Neu: Standard-Firmware esp-hub-base für Wemos D1 Mini ESP32 direkt mitgeliefert

### 0.2.7
- Neu: Wemos D1 Mini ESP32 als Standard-Board, 921600 Baud als Standard

### 0.2.6
- Bugfix: JS-Syntaxfehler im Kompilieren-Tab

### 0.2.5
- Neu: Kompilieren-Tab mit arduino-cli, .ino Upload, Board-Auswahl

### 0.2.4
- Fix: pip3 ohne Flags (Ubuntu pip22 kompatibel)

### 0.2.0
- Neu: Programmieren-Tab mit USB-Flash, ESP erkennen, esptool Auto-Install

### 0.1.0
- Erstveröffentlichung

## License & Support

GNU General Public License v3.0 © MPunktBPunkt — siehe [LICENSE](LICENSE)

If this project is useful, you can support development:

[![Donate](https://img.shields.io/badge/Donate-PayPal-00457C.svg?logo=paypal)](https://www.paypal.com/donate/?business=martin%40bchmnn.de&currency_code=EUR)

