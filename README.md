<img src="icon.png" width="96" align="right" alt="Char Organizer">

# Char Organizer

**Deutsch** | [English](README.en.md)

Dalamud-Plugin für FINAL FANTASY XIV, das Ordnung in deine Charaktere bringt: Leisten, Makros, HUD und Ausrüstungssets verwalten, zwischen Chars abgleichen und sichern.

> **Nutzung auf eigenes Risiko.** Das Plugin ändert Leisten, Makros und HUD-Layout. Sichere vorher alles (Reiter „Sicherung“). Drittprogramme verstoßen gegen die Nutzungsbedingungen von FF14.

## Installation

1. Im Spiel `/xlsettings` eingeben und den Reiter **Experimental** öffnen.
2. Unter **Custom Plugin Repositories** diese Adresse eintragen, mit **+** hinzufügen und speichern:
   ```
   https://raw.githubusercontent.com/Reblys90/PHCS-Test/main/repo.json
   ```
3. `/xlplugins` öffnen, nach **Char Organizer** suchen und installieren.

Öffnen mit `/charorg` oder `/phcs`. Updates kommen über `/xlplugins`.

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

## Fehler oder Wunsch?

Bitte als [Issue](https://github.com/Reblys90/PHCS-Test/issues) melden, am besten mit Versionsnummer und Bild.

---

Kein offizielles Produkt von SQUARE ENIX. FINAL FANTASY XIV © SQUARE ENIX
