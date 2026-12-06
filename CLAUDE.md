# fredagte.github.io

GitHub-Pages-Seite (statisch, `.nojekyll`: jede Datei im Repository wird öffentlich ausgeliefert).

## Regeln
- **Modellwahl:** Vor jeder Aufgabe zuerst sagen, welches Modell sie ausführt, und kurz begründen. Die Wahl richtet sich
  nach der Komplexität: Einfache Aufgaben (kleiner Bugfix, Textänderung, Doku, mechanische Änderung an wenigen Dateien)
  laufen auf dem effizienteren Modell (Sonnet), dazu an einen Subagenten mit `model: sonnet` delegieren. Das stärkere
  Modell (Opus) nur für komplexe Aufgaben (neue Funktion, Architektur, schwierige Fehlersuche über mehrere Dateien).
