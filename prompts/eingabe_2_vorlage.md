# Eingabe für Stufe 2 (Vorlage)

Gilt ab System Prompt 2 v0.9; aktuell ist v0.14 (`prompts/system_2_v0.14.md`, mit Programmprofil Schema 0.5). v0.12 wurde in Lauf 13 getestet und nicht übernommen.

Diese Nachricht folgt im selben Chat auf den System Prompt 2 (oder steht direkt darunter in der ersten Nachricht). Kopiere nur den Teil im Codeblock und ersetze die Teile in spitzen Klammern (die Klammern fallen weg).

```
MODELL: <Name und Version des Modells, genau wie im Auswahlmenü, z. B. Claude Sonnet 5.5 oder Qwen3 30B A3B Instruct 2507>
DATUM: <JJJJ-MM-TT>
LERNGRUPPEN-ID: <z. B. 4713>

=== PROGRAMMPROFIL ===
<Inhalt von programme/<programm>.json>
=== ENDE PROGRAMMPROFIL ===

=== LERNGRUPPE ===
<Inhalt von lerngruppen/<ID>.json>
=== ENDE LERNGRUPPE ===

=== PIKTOGRAMME ===
<Inhalt von assets/pictos/liste.json>
=== ENDE PIKTOGRAMME ===

Erstelle das Material nach den Regeln.
```

Hinweise:
- Für jeden Lauf einen neuen Chat öffnen.
- Das Programmprofil muss von der Bibliothek geprüft sein (keine `belege`, keine `null` in Pflichtfeldern).
- Neu ab v0.13: Programmprofil Schema 0.5 mit `besonderes` und `erlebnisse` (von der Bibliothek geprüft).
- Neu ab v0.9 im Programmprofil: `foto.nachweis` (Bildnachweis, wird unverändert in `rahmen.bilder` übernommen). Das Feld `lesetipps_vor_ort` aus v0.9 entfällt ab v0.10/v0.11 (Zusatzfrage für ⭐⭐⭐ immer).
- Danach prüfen: Ausgabe als JSON speichern und `python3 werkzeuge/validate08.py <Datei>` ausführen, oder in der Lehrkraftansicht unter „Für die Entwicklung“ → „Inhalte laden“ einfügen.
- Kennwerte der Lesestufen: `python3 werkzeuge/stufen.py <Datei>`. In den Testläufen wird nicht nachgefordert (Entscheidung 13.11.2026). Nur als Ausblick: Meldet die Prüfung Regel 18 oder 19, erzeugt `stufen.py` einen Überarbeitungsauftrag (Einsetzen der Antwort mit `--einsetzen`).
- Die Lerngruppe wird über `meta.lerngruppe` nachgeladen; dafür muss `lerngruppen/<ID>.json` schon im Repo liegen.
- Ist die Prüfung ohne Fehler und die redaktionelle Durchsicht abgeschlossen: als `materialien/<ID>.json` ins Repo laden.
