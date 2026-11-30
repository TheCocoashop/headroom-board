# Hausboard

Gemeinsames Haushalts- und Familienboard als **Single-File-PWA**: Kanban, Kategorien, Kalender, Routinen, Gewohnheiten, Wishlist und das **Denkarium** (Schnellerfassung für spontane Gedanken mit Triage und Export nach Apple Erinnerungen).

Dies ist eine Vorlage mit neutralen Namen („Person 1/2“) und zwei Beispielaufgaben pro Kategorie.

## Betrieb

- `hausboard.html` als statische Datei ausliefern (nginx, Caddy, Web Station …) oder lokal im Browser öffnen.
- Daten liegen im `localStorage` des Browsers.
- Optional Sync über Firebase Firestore. Die Config wird im Browser eingetragen und steht nicht im Code. Firestore-Regeln selbst absichern, damit nicht jeder mit der Config lesen und schreiben kann.
- Firestore-Collections: `hausboard`, `hausboard_wishlist`, `hausboard_routinen`, `hausboard_gewohnheiten`, `hausboard_denkarium`.
- Schriften (Google Fonts) und Firebase werden von externen Servern geladen.

## Denkarium – Kurzbefehle

- `?denk` öffnet direkt das Erfassen-Popup, `?denk=Text` speichert sofort.
- Export nach Erinnerungen über den Apple-Kurzbefehl **„Hausboard Erinnerungen“**: Kurzbefehleingabe (Text) → Text teilen (Neue Zeilen) → Wiederholen mit jedem Objekt → Erinnerung hinzufügen.
- Tastatur: `D` oder `⌘K`/`Strg+K`.

## Version

v1.10.0
