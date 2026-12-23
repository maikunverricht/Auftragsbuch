# Auftragsbuch

Führt Auftraggeber, Aufträge und Konditionen. Alle anderen Firmen-Werkzeuge lesen diese Stammdaten.

Live: <https://maikunverricht.github.io/Auftragsbuch/>, eingebettet im [Kontor](https://github.com/maikunverricht/Kontor).

## Aufbau

- Eine einzige `index.html` mit CSS und JavaScript darin. Kein Build, kein Paketmanager, kein Server.
- Daten bleiben im Browser des Geräts oder in einer Datei, die der Nutzer selbst verknüpft.
- Der Block `WERKBANK-BUS` hält die Werkzeuge im selben Browser auf gleichem Stand. Er steht gleichlautend in Auftragsbuch, Stempeluhr, Kontor und `Kontor/personal/`; Änderungen überall nachziehen.

## Daten

- Eigener Bestand: `wb-auftragsbuch-data`. Nur dieses Werkzeug schreibt ihn, die anderen lesen eine Kopie. Feldnamen deshalb nicht ohne Blick auf Stempeluhr, Auftragsstatus, Terminbuch und Rechnungsbuch ändern.
- Der Stundensatz aus Auftrag oder Auftraggeber ist die Grundlage für alle Beträge in Stempeluhr und Rechnungsbuch.
- Neuer Speicherschlüssel oder neue Datenbank: in der Sicherung des Kontors eintragen (siehe `CLAUDE.md` im Kontor-Repo), sonst fehlen die Daten in „Alles sichern“.

## Aussehen

- Vor jeder Arbeit an der Oberfläche den Skill `werkbank-stil` lesen: im Kontor-Repo unter `.claude/skills/werkbank-stil/SKILL.md` ([online](https://github.com/maikunverricht/Kontor/blob/main/.claude/skills/werkbank-stil/SKILL.md)). Er ist die einzige Quelle für den gemeinsamen Stil, hier nichts davon wiederholen.
- Der CSS-Block „Werkbank-Leitstand · gemeinsamer Stil“ ist in allen Werkzeugen gleich. Eigenes gehört in den Teil „Anpassung für dieses Werkzeug“ darunter.

## Arbeitsweise

- Antworten, Oberflächentexte, Kommentare und Commits auf Deutsch.
- Vor jedem Merge Darstellung **und** Funktion im Browser testen: Rechner und iPhone-Breite, hell und dunkel. Das iPhone ist das wichtigste Handy. Wurde nur in Chromium getestet, das dazusagen, denn Safari verhält sich anders.
- `main` ist live: GitHub Pages liefert den Stand nach dem Merge aus, es dauert einige Minuten. Deshalb über Branch und Pull Request arbeiten.
- Das Repo ist öffentlich. Keine echten Kunden-, Personal- oder Lohndaten, Stundensätze, Schlüssel oder Zugänge einchecken, auch nicht als Beispiel.
- Bei größeren Wünschen zuerst die offenen Punkte klären, dann bauen.
