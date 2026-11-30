# System Prompt 2 v0.13: Änderungen und Begründung

Stand: 30.11.2026 · Grundlage: v0.11 (14.11.2026), **nicht** v0.12 · Material-Schema 0.8 unverändert · Programmprofil Schema 0.5 · **getestet in Läufen 14 und 15, übernommen**

## Anlass

Testbefund 21: Die Sachtexte zu „Mama Muh in der Bücherei“ wirken generisch, weil das Programmprofil nur den Ablauf enthält. Stilregeln im Prompt (v0.12, Lauf 13) haben das nicht behoben, sondern die Sprache verschlechtert. Der Vergleich mit dem Entwicklungsprogramm zeigt die Ursache: Bei gleichem Prompt (v0.9) wird der Text lebendig, wenn das Profil eine Rahmenhandlung enthält („Die Kinder werden zu Detektiven und spüren eine gestohlene Bücherkiste … auf“, Lauf 10b), und zählt den Ablauf auf, wenn es keine enthält („Die Kinder lernen die Bibliothek als Ort kennen. Sie erleben … sehen anschließend …“, Lauf 11b).

Der Abgleich mit dem Konzept der Stadtbücherei Düsseldorf (30.11.2026) zeigt: Was das Programm für Kinder besonders macht, steht dort nur verstreut im Ablauf; die Gewichtung (Herzstück ist die Biparcours-Rallye) kennt nur die Bibliothek.

## Grundsatz

Die Verbesserung setzt an der **Eingabe** an, nicht an Stilregeln: Das Bibliotheksformular fragt ausdrücklich nach dem Besonderen (Programmprofil Schema 0.5, Felder 2.5 `besonderes` und 2.6 `erlebnisse`). System Prompt 1 (v0.4) füllt die Felder aus den Unterlagen vor, die Bibliothek prüft und gewichtet. System Prompt 2 baut Abschnitt 1 darauf auf. v0.13 ändert gegenüber v0.11 nur, was dafür nötig ist; so lässt sich eine Wirkung in Lauf 14 dem Profil zuschreiben.

## Änderungen gegenüber v0.11

| Nr. | Stelle | Änderung | Begründung |
| --- | --- | --- | --- |
| 1 | Eingabe | Hinweis auf die Felder `besonderes` und `erlebnisse` und ihre Bedeutung (von der Bibliothek festgelegt, dürfen die Kinder vorher wissen) | neue Felder |
| 2 | Abschnitte, Abschnitt 1 | Inhalt „Was ist das Besondere beim Besuch, und was erlebt ihr dort?“; neue Felder zuerst | Testbefund 21 |
| 3 | neu: „Das Besondere zuerst“ | Abschnitt 1 beginnt mit `besonderes`, nimmt `erlebnisse` auf; Wichtigkeit aus Sicht der Kinder statt Reihenfolge des Ablaufs; ohne die Felder wie bisher | Testbefund 21; keine Stilregel, sondern eine Regel zur Auswahl der Quelle |
| 4 | L2 | Frage knüpft an das Besondere oder ein Erlebnis an, wenn vorhanden | A15 |
| 5 | Grundregel 5 | Marken- und Produktnamen aus dem Profil (z. B. Biparcours) nicht im Kindertext; beschreiben, was es ist | Entscheidung A. Marx, 30.11.2026 (Name sagt Kindern nichts) |
| 6 | Beispiel | unverändert bis auf die Angabe `besonderes` in der Programmbeschreibung und einen Satz im Kommentar; das Beispiel beginnt schon mit dem Besonderen (Schatzkarte) | Testbefund 14: Beispiele nicht ohne Not ändern |
| 7 | Selbstprüfung | Frage 12 (Besonderes zuerst, keine Markennamen) | Konsistenz |
| 8 | Ablauf der Stunde | Frage zu den Vermutungen und Ort des Stöber-Satzes an Website v4_25 angepasst | Konsistenz |
| 9 | `meta.prompt_version` | `"system_2 v0.13"` | – |

Nicht übernommen aus v0.12: Stilregeln S1–S5, neues Beispiel, geänderte Grundidee.

## Eintrag im Programmprofil „Mama Muh in der Bücherei“

Von A. Marx anstelle der Bibliothek ausgefüllt (nach Kenntnis des Programms, abgeglichen mit dem Konzept); Bestätigung durch die Bibliothek über die Einverständniserklärung.

- `besonderes`: „Die Kinder erkunden die Bibliothek bei einer Biparcours-Rallye mit Tablets selbstständig in Gruppen.“ (Konzept: Biparcours-Rallye; „Bevor die Kinder nun alleine loslaufen …“)
- `erlebnisse`: „Im Bilderbuchkino hören die Kinder eine spannende Geschichte von Mama Muh.“ · „Sie lernen Familie Bücherwurm kennen.“ · „Sie rätseln und knobeln ein Lösungswort aus.“ · „Sie lernen die Bibliothek als Ort kennen.“

Bewusst nicht aufgenommen: Mama Muhs Brief an die Kinder (für die Vorbereitung nicht relevant, A. Marx).

## Test: Lauf 14

Bedingungen wie Lauf 11b und 13 (Claude Sonnet 5.5, claude.ai, Testkonto, neuer Chat außerhalb eines Projekts, Memory aus, Denkaufwand „hoch“; keine Nachforderung). Auswertung: Prüfregeln 1–19, Sachprüfung gegen Profil und Konzept, sprachliche Richtigkeit Satz für Satz, Vergleich mit Lauf 11b. Lauf 14 ersetzt 11b nur, wenn er formal fehlerfrei und sprachlich richtig ist, nichts erfindet und in der Durchsicht weniger generisch wirkt.

## Ergebnis (30.11.2026)

- **Lauf 14:** formal fehlerfrei, Lesestufen klar getrennt, Abschnitt 1 beginnt mit der Rallye, nichts erfunden, keine falschen Sätze. Störend (A. Marx): „Außerdem seht ihr eine Präsentation zur Bücherei.“ (aus `worum_geht_es`, inhaltsleer).
- **Profil geändert:** Präsentation aus `worum_geht_es` und `taetigkeiten_weiteres` gestrichen (für die Vorbereitung der Kinder nicht relevant).
- **Lauf 15:** formal fehlerfrei, Lesestufen 5,8 / 7,3 / 11,6 Wörter je Satz, LIX 28,2 / 33,1 / 40,0; keine falschen Sätze; übernommen als `materialien/4714.json`.

Einzelheiten: `testlaeufe_system_2.md`, Läufe 14 und 15, Befund 22.
