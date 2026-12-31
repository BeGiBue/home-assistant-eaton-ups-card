<p align="center">
  <img src="https://raw.githubusercontent.com/BeGiBue/home-assistant-eaton-ups-card/main/images/eaton-ups-card-icon-160.png?v=2" alt="Eaton UPS Card" width="160">
</p>

# Eaton UPS Card

**English** | [Deutsch](https://github.com/BeGiBue/home-assistant-eaton-ups-card#deutsch)

## English

Responsive Home Assistant dashboard card for an Eaton 3S 850 UPS.

<img src="https://raw.githubusercontent.com/BeGiBue/home-assistant-eaton-ups-card/main/screenshots/eaton-ups-normal-350-light.png" width="350" alt="Eaton UPS Card in normal operation">

### Features

- Automatic evaluation of typical NUT status values
- Output voltage, load with progress bar (orange from 70 %, red from 90 %), battery runtime and active power. Readings without an entity do not appear
- Battery runtime in minutes or hours, whatever unit the sensor uses
- Tapping a reading opens the Home Assistant more-info dialog
- Built for portrait and touch: iPhone, iPad and Raspberry Pi kiosk
- Built-in product image and visual editor. Follows your theme

The card follows the language of Home Assistant: English, French, German, Italian, Portuguese, Spanish and Ukrainian. All other languages show English.

### Requirements

- An integration such as NUT must already provide the UPS entities. The card does not connect to the UPS itself.
- Select the entities of your UPS in the visual editor. NUT creates the sensors for battery runtime and real power disabled; enable them first. The card does not monitor or switch the UPS itself.

### Installation

1. Open the card in the Marketplace and install it:

   [![Open in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=BeGiBue&repository=home-assistant-eaton-ups-card&category=plugin)

   Without the button: go to Settings → Marketplace and search for "Eaton UPS Card". Before Home Assistant 2026.11 the same button opens HACS.
2. Reload the browser. The Marketplace adds the dashboard resource itself. If you manage resources in YAML, add the line shown in the install dialog.
3. Edit the dashboard, select "Add card" and choose "Eaton UPS Card".

### Status evaluation

`status_entity` and `status_data_entity` are evaluated together:

- `OL` / `ONLINE` → Online / All OK
- `OL CHRG` / `CHARG` → On mains / Battery charging
- `OB` / `ON BATTERY` → On battery
- `LB` / `LOW` → Battery low (red)
- `RB` / `REPLACE` → Replace battery
- `ALARM` → UPS alarm
- `BYPASS` → Bypass
- `OVER` → Overload
- `FAULT` / `FSD` → Fault
- `OFF` / `OFFLINE` → Off

If the UPS reports several states at once, the most urgent one is shown. If it cannot be reached, the card says so. Unavailable values are shown as "—".

### Image

The default Eaton 3S 850 image is embedded in `eaton-ups-card.js`. If a custom image URL (e.g. `image: /local/images/my_ups.png`) cannot be loaded, the card falls back to it.

### Layout

On narrow cards the four readings form a 2×2 grid. From about 700 px card width they sit in one row. Width is set in Home Assistant's **Layout** settings. There is no fixed height. The height follows the content, and the card reports its minimum height (`min_rows`) to the layout editor.

Independent community project. Eaton and Home Assistant are not affiliated with it and have neither endorsed nor published it. Eaton and Eaton 3S are trademarks of their respective owners. The project logo is an independent community logo, not the official Eaton logo. License: [AGPL-3.0-only](https://github.com/BeGiBue/home-assistant-eaton-ups-card/blob/main/LICENSE).

## Deutsch

[English](https://github.com/BeGiBue/home-assistant-eaton-ups-card#english) | **Deutsch**

Responsive Home-Assistant-Dashboard-Karte für eine Eaton 3S 850 USV.

<img src="https://raw.githubusercontent.com/BeGiBue/home-assistant-eaton-ups-card/main/screenshots/eaton-ups-normal-350-light.png" width="350" alt="Eaton UPS Card im Normalbetrieb">

### Funktionen

- Automatische Auswertung typischer NUT-Statuswerte
- Ausgangsspannung, Last mit Fortschrittsbalken (orange ab 70 %, rot ab 90 %), Akkulaufzeit und Wirkleistung. Werte ohne Entität erscheinen nicht
- Akkulaufzeit in Minuten oder Stunden, egal welche Einheit der Sensor hat
- Tippen auf einen Messwert öffnet den Mehr-Informationen-Dialog
- Optimiert für Hochformat und Touch: iPhone, iPad und Raspberry-Pi-Kiosk
- Eingebettetes Produktbild und grafischer Editor. Folgt dem Theme

Die Karte folgt der Sprache von Home Assistant: Deutsch, Englisch, Französisch, Italienisch, Portugiesisch, Spanisch und Ukrainisch. Bei allen anderen Sprachen erscheint sie auf Englisch.

### Voraussetzungen

- Eine Integration wie NUT muss die USV-Entitäten bereitstellen. Die Karte verbindet sich nicht selbst mit der USV.
- Wähle die Entitäten deiner USV im grafischen Editor aus. NUT legt die Sensoren für Akkulaufzeit und Wirkleistung deaktiviert an, aktiviere sie vorher. Die Karte überwacht und schaltet die USV nicht selbst.

### Installation

1. Karte im Marketplace öffnen und installieren:

   [![Im Marketplace öffnen](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=BeGiBue&repository=home-assistant-eaton-ups-card&category=plugin)

   Ohne Button: Einstellungen → Marketplace, nach „Eaton UPS Card“ suchen. Vor Home Assistant 2026.11 führt derselbe Button zu HACS.
2. Browser neu laden. Die Dashboard-Ressource trägt der Marketplace selbst ein. Wer Ressourcen in YAML pflegt, ergänzt die Zeile aus dem Installationsdialog.
3. Dashboard bearbeiten, „Karte hinzufügen“ und „Eaton UPS Card“ wählen.

### Statusauswertung

`status_entity` und `status_data_entity` werden gemeinsam ausgewertet:

- `OL` / `ONLINE` → Online / Alles in Ordnung
- `OL CHRG` / `CHARG` → Netzbetrieb / Akku wird geladen
- `OB` / `ON BATTERY` → Batteriebetrieb
- `LB` / `LOW` → Akku niedrig (rot)
- `RB` / `REPLACE` → Akku tauschen
- `ALARM` → Alarm der USV
- `BYPASS` → Bypass
- `OVER` → Überlast
- `FAULT` / `FSD` → Störung
- `OFF` / `OFFLINE` → Ausgeschaltet

Meldet die USV mehrere Zustände zugleich, erscheint der dringendste. Ist sie nicht erreichbar, sagt die Karte das. Nicht verfügbare Werte werden als „—“ angezeigt.

### Bild

Das Standardbild der Eaton 3S 850 ist in `eaton-ups-card.js` eingebettet. Kann eine eigene Bild-URL (z. B. `image: /local/images/meine_usv.png`) nicht geladen werden, fällt die Karte darauf zurück.

### Layout

Bei schmaler Karte stehen die vier Messwerte im 2×2-Raster. Ab ca. 700 px Kartenbreite stehen sie in einer Reihe. Die Breite wird über die **Layout**-Einstellungen festgelegt. Eine feste Höhe gibt es nicht. Sie ergibt sich aus dem Inhalt, und die Karte meldet dem Layout-Editor ihre Mindesthöhe (`min_rows`).

Unabhängiges Community-Projekt ohne Verbindung zu Eaton oder Home Assistant. Beide haben es weder unterstützt noch herausgegeben. Eaton und Eaton 3S sind Marken ihrer jeweiligen Rechteinhaber. Das Projektlogo ist ein eigenständiges Community-Logo und nicht das offizielle Eaton-Logo. Lizenz: [AGPL-3.0-only](https://github.com/BeGiBue/home-assistant-eaton-ups-card/blob/main/LICENSE).
