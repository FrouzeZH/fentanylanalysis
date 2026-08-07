# Analysis I & II Prüfungstrainer

Prüfungsvorbereitung für Analysis I & II (ETH D-ITET/RW, Dr. F. Ziltener),
Prüfung 21.08.2026.

## Live

Nach dem Aktivieren von GitHub Pages erreichbar unter
`https://frouzezh.github.io/fentanylanalysis/`

Eine andere version benoetigt ein Claude Account, um KI features zu aktivieren:
`https://claude.ai/public/artifacts/a537dd58-149d-4068-8fca-9b1232fb6544`

## Inhalt

- 10 Themen mit Lernkarte (Intuition → Methode → häufige Fehler → Beispiel → ZF-Zeile)
- 27 seed-basierte Aufgaben (Multiple Choice, Kurzantwort, Freitext), 115 Punkte
- Prüfungssimulation (60 min Kurzprobe / 240 min Vollsimulation), MC-Block zuerst
- Diagnose nach Thema und Teilkompetenz
- Fehlerprofil mit Fehlertyp und Korrekturregel
- ZF-Baukasten für die 8 handschriftlichen A4-Seiten
- Helles / dunkles Design

## Technisches

Eine einzelne `index.html`, keine Build-Schritte, keine Abhängigkeiten ausser
KaTeX und math.js (beide vom CDN). Der Fortschritt liegt im `localStorage` des
Browsers — also pro Gerät getrennt, und weg beim Löschen der Browserdaten.

Nicht enthalten in dieser statischen Version: KI-Bewertung von Freitextantworten
und der Frag-Modus. Beides braucht einen Anthropic-Zugang und läuft nur im
Claude-Artefakt. Freitextaufgaben werden hier gegen die Musterlösung und die
Rubrik selbst bewertet.

## Bedienung

Kurs → Thema wählen → Lernkarte lesen → Aufgaben lösen.
Prüfung → auf Papier rechnen (wie in der echten Prüfung), danach selbst bewerten.
