# System Prompt 2 v0.14: Änderungen gegenüber v0.13

Stand 01.12.2026. Grundlage v0.13 (Lauf 15, Material der Befragung). Anlass: Gerätetest durch A. Marx am 01.12.2026; die ⭐-Fassung von Lauf 15 wirkt für schwache Leserinnen und Leser zu schwer, obwohl sie die Kennwerte erfüllt (5,8 Wörter je Satz, keine Nebensätze, LIX 28,2).

## Befund an Lauf 15 (⭐)

| Merkmal | Beispiel |
| --- | --- |
| Zeitsprung rückwärts über die Abschnittsgrenze | Abschnitt 1 Rallye, Abschnitt 2 „Davor geht ihr ins Bilderbuchkino.“ |
| Trennbare Verben mit Teil am Satzende | „zieht … los“, „knobelt … aus“, „lernt … kennen“ |
| Lange oder fremde Wörter | selbstständig, Lösungswort, Bilderbuchkino, Bücherwurm, Rallye, Tablets |
| Rückverweis über die Satzgrenze | „Sie steht in einem Buch.“ (*sie* = die Geschichte) |
| Verweiswörter | „Dabei“, „Davor“ |

Die Kennwerte (Wörter je Satz, Nebensätze, LIX) steuern die Satzebene. Wortebene und Textaufbau erfassen sie nicht.

## Änderungen

1. Neuer Unterabschnitt „Die ⭐-Fassung“ mit fünf Regeln für `stufe1` (E1 feste Zeitangaben, E2 keine Rückverweise, E3 keine trennbaren Verben mit Teil am Satzende, E4 kurze bekannte Wörter, nötige schwere Wörter einmal erklären, E5 eine Aussage pro Satz), je mit falschem und richtigem Beispiel aus dem erfundenen Programm „Der Kartenschatz“ (nicht aus dem Referenzprogramm, um Übernahme von Programmwörtern zu vermeiden).
2. „Verbundene Sätze“: Verweis auf die eigenen Regeln für ⭐ (dort, dabei gelten in ⭐ nicht).
3. Beispiel ⭐ an E2 angepasst („Mit ihr“ und „Dort“ entfernt; 157 Zeichen).
4. Selbstprüfung: neue Frage 13 zu E1–E5.
5. `prompt_version` „system_2 v0.14“.

Unverändert: höchstens 8 Wörter je Satz in ⭐ (die Satzlänge ist nicht das Problem; Prüfregel 18 und `stufen.py` bleiben unverändert), alle Regeln für ⭐⭐ und ⭐⭐⭐, Brief, Antwortbrief, Übersetzungen.

## Erwartung und Risiko

Erwartet: ⭐ in zeitlicher Ordnung mit festen Zeitangaben, ohne trennbare Verben und Rückverweise. Risiko: Der Lauf erzeugt alle Fassungen neu; ⭐⭐ und ⭐⭐⭐ können schlechter ausfallen (vgl. Lauf 13). E2 kann zu Wiederholungen führen, die die 180 Zeichen sprengen. Fällt Lauf 16 schlechter aus, bleibt Lauf 15 das Material der Befragung.

## Nicht automatisch geprüft

E1–E5 prüft weder `validate08.py` noch `stufen.py`; Prüfung durch Durchsicht.
