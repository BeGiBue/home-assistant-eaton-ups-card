# Changelog

Alle relevanten Änderungen an diesem Projekt werden in dieser Datei dokumentiert.

## 2.2.0 - 2027-01-01

- Fixed: when the UPS reports that its battery needs replacing or raises an alarm, the card now shows this in orange. Previously it showed "All OK" in green. / Behoben: Meldet die USV, dass der Akku ersetzt werden muss, oder einen Alarm, zeigt die Karte das jetzt in Orange. Vorher stand dort grün „Alles in Ordnung“.
- Changed: "Battery low" is now red instead of orange. It also stays visible when the UPS starts the shutdown at the end of a power failure, instead of switching to "Fault". / Geändert: „Akku niedrig“ erscheint jetzt rot statt orange. Es bleibt auch stehen, wenn die USV am Ende eines Stromausfalls das Herunterfahren einleitet, statt auf „Störung“ zu wechseln.
- Fixed: if the UPS cannot be reached, the card says "Not reachable" and no longer shows a green runtime icon. / Behoben: Ist die USV nicht erreichbar, steht dort „Nicht erreichbar“, und das Symbol der Akkulaufzeit bleibt nicht mehr grün.
- Battery runtime appears in minutes or hours, whatever unit the sensor uses. / Die Akkulaufzeit erscheint in Minuten oder Stunden, egal welche Einheit der Sensor hat.
- Changed: readings without an entity no longer appear as empty tiles, and new cards only start with entities that exist. If the default entity exists, the card still uses it. / Geändert: Werte ohne Entität erscheinen nicht mehr als leere Kacheln, und neue Karten starten nur mit vorhandenen Entitäten. Gibt es die voreingestellte Entität, nutzt die Karte sie weiterhin.
- New: French, Italian, Portuguese, Spanish and Ukrainian. / Neu: Französisch, Italienisch, Portugiesisch, Spanisch und Ukrainisch.

Existing cards keep their settings. A tile that only shows "—" disappears when you clear its field in the editor. / Bestehende Karten behalten ihre Einstellungen. Eine Kachel, die nur „—“ zeigt, verschwindet, wenn du ihr Feld im Editor leerst.

## 2.1.3 - 2026-11-20

- Maintenance: test and build tools updated, no functional changes. / Wartung: Test- und Build-Werkzeuge aktualisiert, keine Änderungen an der Funktion.

## 2.1.2 - 2026-11-11

- The card no longer rebuilds its content on every value change. It adjusts only what changed: tiles and the device image stay in place, so the keyboard focus is kept, the load bar glides to the new value and the image is not reloaded. / Die Karte baut ihren Inhalt nicht mehr bei jeder Wertänderung neu auf. Sie gleicht nur an, was sich geändert hat: Kacheln und Gerätebild bleiben bestehen, der Tastaturfokus bleibt erhalten, der Lastbalken gleitet zum neuen Wert und das Bild wird nicht neu geladen.
- Fixed: with the image next to the title (`image_mode: inline`) the card could jitter around 340 px width when the page scrollbar appeared and disappeared. The image area now has a fixed height (with `scale` above 1 the card can be up to about 20 px taller between 350 and 480 px), and the wide (from 700 px) and very narrow (up to 340 px) layouts switch with the same ±12 px tolerance as the font steps. / Behoben: Mit dem Bild neben dem Titel (`image_mode: inline`) konnte die Karte um 340 px Breite zappeln, wenn die Scrollleiste der Seite ein- und ausblendete. Der Bildbereich hat jetzt eine feste Höhe (mit `scale` über 1 kann die Karte zwischen 350 und 480 px bis zu etwa 20 px höher sein), und das breite (ab 700 px) und das sehr schmale Layout (bis 340 px) schalten mit derselben Toleranz von ±12 px wie die Schriftstufen.
- A custom image that cannot be loaded is no longer requested again on every update. / Ein eigenes Bild, das sich nicht laden lässt, wird nicht mehr bei jeder Aktualisierung erneut angefordert.
- Browser tests added. / Browser-Tests ergänzt.

## 2.1.1 - 2026-11-08

- Fixed: the card could jitter (font size and height switching back and forth quickly) when its width was close to a font step (e.g. 400 px) and the page scrollbar appeared and disappeared as a result. The font step is now chosen with ±12 px hysteresis and no longer flips on small width changes. / Behoben: Die Card konnte zappeln (Schrift und Höhe wechselten schnell hin und her), wenn ihre Breite knapp an einer Schriftstufe lag (z. B. 400 px) und die Scrollleiste der Seite dadurch ein- und ausgeblendet wurde. Die Schriftstufe wird jetzt mit ±12 px Hysterese gewählt und kippt bei kleinen Breitenänderungen nicht mehr.

## 2.1.0 - 2026-11-04

- The card and its editor now appear in English by default and in German when Home Assistant is set to German. / Karte und Editor erscheinen jetzt standardmäßig auf Englisch und auf Deutsch, wenn Home Assistant auf Deutsch eingestellt ist.
- README shortened and available in English and German. / README gekürzt und auf Englisch und Deutsch verfügbar.

## 2.0.1 - 2026-10-28

- Aufräumarbeiten ohne Funktionsänderung: Begrenzung der Kartengröße an einer Stelle zusammengeführt, einen überflüssigen Merker, eine nie zutreffende Prüfung und wirkungslose Gestaltungsregeln entfernt. Aussehen, Konfiguration und Verhalten bleiben unverändert.
- Repository verschlankt: nicht benötigte Logo-Dateien und Bildquelle, interne Release-Checkliste und die Pflicht-Dateien `RELEASE_NOTES_<Version>.md` entfernt (der Release-Text kommt jetzt aus diesem Changelog), doppelte Aussagen in der README gestrichen.

## 2.0.0 - 2026-10-24

- Aufnahme in den offiziellen HACS-Katalog; Installation über die HACS-Suche als Standardweg dokumentiert.
- Migration bestehender Custom-Repositories beschrieben: nur den benutzerdefinierten Eintrag entfernen, die Installation und vorhandene Dashboard-Konfigurationen erhalten; danach HACS aktualisieren und prüfen, dass die Installation weiterhin erkannt wird.
- README auf Funktionen, Voraussetzungen, Konfiguration und Bedienung ausgerichtet.
- Adversariale Rendering-Tests für DOM-Ausgaben, Entity-Werte, Attribute, Bild-URLs und Home-Assistant-Schnittstellen ergänzt.
- Major-Version als Kennzeichnung des HACS-Katalogeintrags: kein automatischer Hinweis auf Breaking Changes; vorhandene Kartentypen und Konfigurationen bleiben kompatibel.

## 1.2.3

- Neue, im Browser erstellte Vorschauen aus dem unveränderten Original-Code in der README.
- Vorschau-Bilder über absolute Raw-URLs für die Anzeige in GitHub und HACS eingebunden.
- Versionsangaben für das Patch-Release aktualisiert.

Keine Änderungen an der Funktionsweise der Karte oder Integration.

## 1.2.2 - 2026-10-08

### Dokumentation

- Release Notes 1.0.0: Lizenzangabe auf AGPL-3.0 korrigiert (stand dort noch CC BY-NC 4.0).
- Release-Checkliste auf den aktuellen Ablauf gebracht (vorher Stand 1.0.0).
- README verweist im Abschnitt „Release“ auf alle Versionen statt nur auf 1.0.0.
- `.gitignore` ergänzt.

## 1.2.1 - 2026-10-06

### Behoben

- Die Card ragte über ihren Bereich hinaus, wenn im Layout-Editor zu wenige Zeilen eingestellt waren; nachfolgende Karten rutschten hinein. Die Card meldet jetzt ihre benötigte Mindesthöhe (`min_rows`), kleinere Werte lässt der Editor nicht mehr zu. Eine zuvor zu klein eingestellte Höhe wird automatisch auf die Mindesthöhe angehoben.
- Innenabstand oben in px statt em, damit der Titel auf gleicher Höhe beginnt wie bei der NAS Card.

## 1.2.0 - 2026-10-06

### Geändert

- Glas-Look: Hintergrund, Rand und Blur kommen vom Theme (z. B. Frosted Glass). Status als Pill, Messwerte linksbündig mit Icon-Chip, großer Zahl und kleiner Einheit.
- Last mit Fortschrittsbalken (orange ab 70 %, rot ab 90 %).
- Optimiert für Hochformat (iPhone, iPad, Raspberry-Pi-Kiosk): alle Größen in em, die Schrift wächst mit der Kartenbreite; ab ca. 700 px stehen die vier Messwerte in einer Reihe, darunter in 2×2; die Höhe ergibt sich aus dem Inhalt.
- Touch: größere Tippflächen, kein Hover-Zwang, keine Textauswahl, kein filter: blur.
- Neue Option image_mode: Gerätebild groß im Hintergrund (Standard) oder neben dem Titel (inline). Das Bild ist jetzt in der Datei eingebettet.
- Neue Option scale (0,8 – 1,8) für Kiosk-Displays.
- Die Card zeichnet nur bei geänderten Werten neu; nicht verfügbare Werte erscheinen als „—“.

### Entfernt

- USV-Badge oben rechts.

## 1.0.4 - 2026-10-03

### Geändert

- Messwerte in den vier Feldern mittig ausgerichtet.
- Messwert-Schrift um etwa 5 % vergrößert.
- Farbschema an die NAS Card angeglichen.
- Theme-Variablen für Primär-, Erfolgs-, Warn- und Fehlerfarben übernommen.
- Kartenhintergrund und Panel-Farben an die NAS Card angeglichen.

## 1.0.0 - 2026-10-02

### Hinzugefügt

- Erste stabile Veröffentlichung der Eaton UPS Card für Home Assistant.
- Responsive Lovelace Custom Card für eine Eaton 3S 850 USV.
- Anzeige von Ausgangsspannung, Last, Akkulaufzeit und Wirkleistung.
- Automatische Interpretation typischer NUT-Statuswerte.
- Native Home-Assistant-Entity-Picker im grafischen Karteneditor.
- Theme-sensitive Darstellung für Light Mode, Dark Mode und benutzerdefinierte Themes.
- Eingebettetes Produktbild ohne zusätzliche HACS-Asset-Abhängigkeit.
- Festes 2×2-Messwertlayout.
- Home-Assistant-Layout-Unterstützung über `getGridOptions()`.
- Klickbare Messwerte mit Home-Assistant-Mehr-Informationen-Dialog.
- README mit Screenshot, HACS-Installationsbutton und Projektlogo.
- Release Notes für Version 1.0.0.

### Lizenz

- Projekt unter GNU Affero General Public License v3.0 (AGPL-3.0).
