# Einstellung für das Bierpong-Spiel

Dieses Repository speichert nur den Härtegrad des Spiels in `einstellung.json`.
Die Admin-Seite des Spiels schreibt die Datei, alle Handys lesen den Wert.

Veröffentlicht wird nur einer der drei erlaubten Werte: `entspannt`, `normal` oder `eskalativ`.
Das erledigt der Ablauf in `.github/workflows/veroeffentlichen.yml`. Alles andere in diesem Repository kommt nie ins Netz.

Nicht löschen und nicht umbenennen: Sonst gilt im Spiel dauerhaft der zuletzt bekannte Härtegrad.
