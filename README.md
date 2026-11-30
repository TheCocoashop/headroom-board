# Hausboard

Ein ruhiges, gemeinsames Board für Haushalt und Familie, in einer einzigen HTML-Datei.

## Warum es das gibt

Hausboard ist aus dem Alltag eines Haushalts entstanden, in dem nicht alle gleich ticken. Vieles, was erledigt werden will, steckt in einem Kopf, taucht im falschen Moment auf oder geht verloren. Gängige Projektwerkzeuge setzen voraus, dass man sie regelmäßig pflegt, sich durch Ebenen klickt und nach einer Pause noch weiß, wo man war.

Gesucht war etwas Niederschwelliges:

- **alles auf einer Seite**, ohne verschachtelte Projekte,
- **schnell wieder drin**, auch nach Tagen oder Wochen ohne Blick darauf,
- **Gedanken sofort loswerden**, ohne sie gleich einordnen zu müssen,
- **gemeinsam sichtbar**, was ansteht, damit es nicht eine Person allein im Kopf tragen muss.

## Für wen es hilfreich sein könnte

Vor allem für Menschen mit **ADHS** oder **AuDHS** (Autismus und ADHS) und für die Menschen, die mit ihnen zusammenleben. Einiges kann dabei helfen:

| Im Alltag | Im Hausboard |
|---|---|
| Ein Gedanke ist da und gleich wieder weg | **Denkarium:** sofort notieren, später sortieren |
| Eine große Aufgabe lässt sich nicht anfangen | **Teilaufgaben** und eine Angabe zum **Aufwand** (z. B. unter 30 Minuten) |
| Was nicht sichtbar ist, existiert nicht | **Übersicht** über alles Offene und in Arbeit |
| Wiederkehrendes muss jedes Mal neu erinnert werden | **Routinen** und **Gewohnheiten** |
| „Wer wollte das machen?“ | **Zuständigkeit** je Person oder gemeinsam |

Das ist kein Therapie- oder Medizinprodukt und ersetzt keine Beratung. Es ist ein Werkzeug aus der Praxis, nicht wissenschaftlich geprüft. Was der einen Person hilft, kann eine andere stören.

**Gut zu wissen:** Hausboard zeigt Fälligkeiten und „Überfällig“ an, zählt Gewohnheiten in Tagen am Stück und kennt eine Markierung „dringend“. Das motiviert manche und setzt andere unter Druck, besonders bei einem ausgeprägten Bedürfnis nach Autonomie (PDA-Profil). Fälligkeiten und Dringlichkeit sind freiwillig und können einfach leer bleiben.

## Was drin ist

Kanban-Übersicht, Kategorien, Fälligkeiten und Kalender, Routinen, Gewohnheiten, Wunschliste und das Denkarium mit Export nach Apple Erinnerungen. Die Vorlage hat neutrale Namen („Person 1“ und „Person 2“) und zwei Beispielaufgaben pro Kategorie, die du löschen kannst.

## Loslegen

1. `hausboard.html` herunterladen und im Browser öffnen, oder als statische Datei ausliefern (nginx, Caddy, Web Station …).
2. Beispielaufgaben löschen, eigene eintragen.

Ohne weitere Einrichtung bleiben die Daten im `localStorage` des jeweiligen Browsers.

### Abgleich zwischen Geräten (optional)

Der Abgleich läuft über Firebase Firestore. Die Konfiguration wird im Browser eingetragen und steht nicht im Code.

**Wichtig:** Sichere die Firestore-Regeln selbst ab, sonst kann jeder mit der Konfiguration deine Daten lesen und ändern. Familienaufgaben können sehr persönlich sein.

Verwendete Collections: `hausboard`, `hausboard_wishlist`, `hausboard_routinen`, `hausboard_gewohnheiten`, `hausboard_denkarium`.

Schriften (Google Fonts) und Firebase werden von externen Servern geladen.

### Denkarium und Kurzbefehle

- `?denk` öffnet direkt das Erfassen, `?denk=Text` speichert sofort.
- Export nach Erinnerungen über den Apple-Kurzbefehl **„Hausboard Erinnerungen“**: Kurzbefehleingabe (Text) → Text teilen (Neue Zeilen) → Wiederholen mit jedem Objekt → Erinnerung hinzufügen.
- Tastatur: `D` oder `⌘K` / `Strg+K`.

## Mitmachen

Rückmeldungen sind willkommen, gerade von Menschen, die anders ticken: Was hilft, was stört, was fehlt? Am einfachsten als Issue. Bitte keine privaten Angaben oder Gesundheitsdaten hineinschreiben, Issues sind öffentlich.

## Lizenz

Copyright (C) 2026 TheCocoashop

[GNU Affero General Public License v3.0](LICENSE) oder neuer. Du darfst Hausboard nutzen, ändern und weitergeben. Wer eine geänderte Version weitergibt oder anderen über ein Netzwerk anbietet, muss den Quellcode unter derselben Lizenz zugänglich machen. Ohne jede Gewährleistung.

Version: v1.10.0
