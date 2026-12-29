<img src="icon.png" width="96" align="right" alt="Char Organizer">

# Char Organizer

**Deutsch** | [English](README.en.md)

Dalamud-Plugin für FINAL FANTASY XIV, das Ordnung in deine Charaktere bringt: Leisten, Makros, HUD und Ausrüstungssets verwalten, zwischen Chars abgleichen und sichern.

> **Nutzung auf eigenes Risiko.** Das Plugin ändert Leisten, Makros und HUD-Layout. Sichere vorher alles (Reiter „Sicherung“). Drittprogramme verstoßen gegen die Nutzungsbedingungen von FF14.

## Installation

1. Im Spiel mit **Esc** das Systemmenü öffnen und **Dalamud-Einstellungen** wählen (oder `/xlsettings` eingeben). Dort in den Reiter **Experimentell** gehen, auf Englisch „Experimental“.
2. Unter **Drittanbieter-Quellen** („Custom Plugin Repositories“) diese Adresse eintragen, mit **+** hinzufügen und speichern:
   ```
   https://raw.githubusercontent.com/Reblys90/PHCS-Test/main/repo.json
   ```
3. Im Systemmenü **Dalamud Plugins** wählen (oder `/xlplugins` eingeben), nach **Char Organizer** suchen und installieren.

**Öffnen:** im Plugin-Installer unter „Installierte Plugins“ bei Char Organizer auf den Knopf zum Öffnen klicken, oder `/charorg` bzw. `/phcs` eingeben.

**Aktualisieren:** im Plugin-Installer auf „Plugins aktualisieren“ klicken.

Eine Kurzanleitung gibt es auch im Spiel: **?** in der Titelzeile oder „Einstellungen“ → „Anleitung öffnen“.

## Erste Schritte

1. **Sichern:** „Sicherung“ → „Sicherungen verwalten …“ → „Als ZIP speichern“, dort „alle Chars“ wählen.
2. **Namen lernen lassen:** Logge dich mit jedem Char einmal ein, dann zeigt das Plugin Namen statt Ordnernummern.
3. **Quelle wählen:** Unter „Chars“ den Char voreinstellen, von dem kopiert werden soll.

## Funktionen

| Reiter | Was er kann |
|---|---|
| **Sync** | Leisten, Makros, Tastenbelegung und HUD von einem Char, einer Vorlage oder einer Sicherung auf andere Chars kopieren: alles, einzeln ausgewählt oder nur für bestimmte Berufe und Rollen. Tastenbelegung nur bei Chars, die nicht eingeloggt sind |
| **Chars** | Bekannte Chars und die voreingestellte Quelle |
| **Anzeigen** | Leisten und HUD-Elemente mit der Maus verschieben, ausrichten und in der Form ändern, Zwischenstände speichern |
| **Makros** | Leisten-, Craft- und Klassen-Makros anlegen, Makros sortieren und bearbeiten |
| **Sets** | Ausrüstungssets sortieren, gruppieren und als Menü auf die Leiste legen |
| **Sicherung** | Sichern, wiederherstellen, als ZIP speichern und auf einem anderen PC einspielen |

Reiter, die du nicht brauchst, blendest du unter „Einstellungen“ aus. Dort stellst du auch die Größe für alles ein, jede Seite kann zusätzlich ihre eigene haben.

### Craft-Makros

- Rotation aus der Zwischenablage einfügen, zum Beispiel aus Teamcraft. Namen aus anderen Spielsprachen werden übersetzt.
- „Prüfen und aufräumen“ entfernt Überschriften, Leerzeilen und fremden Text. Bei unpassenden Zeilen wirst du gefragt.
- Lange Rotationen werden auf mehrere Makros mit höchstens 15 Zeilen verteilt. Die Vorschau zeigt vorher, was angelegt wird.
- Je Makro ein eigenes Symbol: Fähigkeiten, Gegenstände, Handwerker- und Sammlerscheine und mehr.

Es entstehen normale Spiel-Makros. Sie laufen auch ohne das Plugin, und jeden Teil drückst du selbst.

### Leisten bearbeiten

- **Strg + Ziehen** verschiebt, tauscht oder entfernt Inhalte einer Leiste.
- **„Bearbeiten: an / aus“** in der Titelzeile bestimmt, ob die Leistensperre des Spiels beachtet wird.
- **„Zurück“** nimmt bis zu 10 Änderungen an den Leisten zurück.

### Einstellungen

- **Größe:** global für alle Seiten. Oben auf jeder Seite lässt sich eine eigene Größe wählen, die vorgeht.
- **Reiter anzeigen:** Reiter und Unterreiter ein- und ausblenden.
- **Schalter in der Server-Infoleiste:** „CO: an/aus“ neben Uhrzeit und Welt, um das Bearbeiten ohne Fenster umzuschalten.
- **Beim Einloggen fragen:** meldet sich, wenn ein Char von der Quelle abweicht.
- **Beim Ausloggen automatisch kopieren:** überträgt ohne Rückfrage, sobald du den Quell-Char ausloggst.

## Neu in den letzten Versionen

<!-- neu:start (kommt automatisch aus CHANGELOG.md) -->

**0.3.59**
- README: Installation auch über das Menü im Spiel, Einstellungen erklärt, Neuerungen je Version; dieselben stehen im Plugin-Installer

**0.3.58**
- Größe: Makroraster und feste Breiten wachsen jetzt mit, jede Seite und jedes Fenster ist einstellbar
- Globale Größe unter Einstellungen, die eigene Größe einer Seite geht vor

**0.3.57**
- Anleitung: Einführung, Reiter und Unterreiter einzeln aufklappbar

**0.3.56**
- Kurzanleitung im Spiel, deutsch und englisch: "?" in der Titelzeile oder unter Einstellungen
- Neues Plugin-Bild

**0.3.55**
- Zusätze "Experimental" und "Alpha" entfernt, README auf Deutsch und Englisch

**0.3.54**
- Craft-Makros: "Code löschen" leert die ganze Rotation, mit "Rückgängig"

**0.3.53**
- Craft-Makros: "Prüfen und aufräumen" erledigt unnötige Zeilen, unpassende Zeilen und Übersetzung in einem Durchgang

**0.3.52**
- Craft-Makros: unnötige Zeilen auch je Teil löschen; "Rückgängig" gilt auch für entfernte Teile

**0.3.51**
- Craft-Makros: "Unnötige Zeilen löschen" wirkt mit einem Klick, "Auswählen" zeigt die Liste; auch die Trennzeile --- lässt sich löschen

**0.3.50**
- Symbolauswahl: Reiter "Scheine" nur noch mit Scheinen, getrennt nach Handwerker, Sammler und Himmelsstadt

<!-- neu:ende -->

## Fehler oder Wunsch?

Bitte als [Issue](https://github.com/Reblys90/PHCS-Test/issues) melden, am besten mit Versionsnummer und Bild.

---

Kein offizielles Produkt von SQUARE ENIX. FINAL FANTASY XIV © SQUARE ENIX
