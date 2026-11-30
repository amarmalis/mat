# System Prompt 2 v0.12: Änderungen und Begründung

Stand: 30.11.2026 · Grundlage: v0.11 (14.11.2026) · Material-Schema 0.8 unverändert · **getestet in Lauf 13, nicht übernommen** (aktuell bleibt v0.11)

## Anlass

Durchsicht der Website v4_25 mit Material 4714 (Lauf 11b, v0.9) am Gerät, 30.11.2026 (A. Marx): Die Sachtexte wirken generisch. Sie erfüllen alle Prüfregeln (Regeln 1–19, mit Warnung zu Regel 18), lesen sich aber wie ein Ablaufplan.

Beispiel ⭐⭐ (Lauf 11b, Abschnitte 1 und 2, gekürzt):

> Beim Besuch seht ihr ein Bilderbuchkino … Danach seht ihr eine Präsentation, die euch die Bücherei zeigt. … Danach geht ihr in Gruppen auf Rallye … Wenn ihr die Briefe gefunden habt, knobelt ihr ein Lösungswort aus. Am Ende sucht ihr nach dem kleinen Bücherwurm.

## Befund

1. **Ablaufprotokoll:** Die Abschnitte zählen die Programmpunkte in zeitlicher Folge auf („Beim Besuch … Danach … Danach … Am Ende“).
2. **Programmwörter:** Wörter aus dem Konzept der Bibliothek bleiben stehen („Präsentation, die euch die Bücherei zeigt“), vgl. Testbefund 18.
3. **Das Auffällige steht am Schluss:** Versteckte Briefe, Lösungswort und Bücherwurm, also die Dinge, die Kinder neugierig machen, stehen am Ende einer Aufzählung.
4. **Wiederholung:** „seht ihr“ zweimal in einem Abschnitt, gleiche Satzanfänge.

## Ursachen im Prompt (v0.9–v0.11)

- **Grundidee:** „Der Sachtext sagt den Kindern, was sie beim Besuch erwartet“ mit dem Muster „Beim Besuch werdet ihr …“ legt einen Bericht über den Ablauf nahe.
- **Grundsatz „Verbundene Sätze“:** Die Beispiele für Verbindungen („dort, dann, dabei, am Ende“) sind überwiegend Zeitwörter und fördern die Abfolge.
- **Beispiel „Kartenschatz“:** Es ist selbst chronologisch gebaut („Beim Besuch bekommt ihr … Mit ihr geht ihr … An jeder Station …“). Nach Testbefund 14 übernimmt Sonnet Satzanfang und Frageform der Beispiele; Beispiele steuern die Form stärker als Verbote.
- **Grundregel 1 (nur Belegtes):** Sie ist richtig und bleibt. Ohne Stilregeln führt sie aber zum Nacherzählen des Profils in dessen Reihenfolge und Wortwahl. Das ist der Zielkonflikt zwischen Quellentreue (Voraussetzung, begründet A4) und Neugier (A15).

## Änderungen

| Nr. | Stelle | Änderung | Begründung |
| --- | --- | --- | --- |
| 1 | Grundidee Sachtext | „… und macht sie neugierig darauf. Er ist kein Ablaufplan, sondern zeigt zuerst das, was für Kinder am meisten auffällt“; Muster „Beim Besuch werdet ihr …“ gestrichen | Ursache 1 |
| 2 | Grundsatz „Verbundene Sätze“ | Verbindungen über Dinge und Personen (dort, dabei, damit, mit ihr, darin), nicht über die Uhrzeit | Ursache 2 |
| 3 | neu: Abschnitt „Stil des Sachtexts“, Regeln S1–S5 | S1 konkreter Einstieg; S2 höchstens ein Zeitwort der Abfolge je Abschnitt und Fassung; S3 Kinderwörter statt Programmwörter, ohne Hinzufügen; S4 keine erfundenen Zusammenhänge („um … zu“, „damit“, „weil“ nur, wenn im Profil); S5 Abwechslung bei Satzanfängen und Verben | Befund 1–4; prüfbar formuliert wie L1–L4 (Entscheidung 11.11.2026: Regeln statt Adjektive, vgl. Testbefund 12) |
| 4 | L2 | Frage zu einem konkreten Detail aus dem Profil; keine allgemeine Frage („Was erwartet euch wohl?“) | Befund 3; A15 |
| 5 | Beispiel „Kartenschatz“ | neu geschrieben: Einstieg mit der Schatzkarte, keine Abfolge, ein Zeitwort je Fassung, Zusammenhang nur, wo die (erweiterte) Programmbeschreibung ihn nennt; Kennwerte geprüft mit `stufen.py` (⭐ 6,0 / ⭐⭐ 9,8 / ⭐⭐⭐ 14,5 Wörter je Satz; Nebensätze 0 / 25 / 75 %; LIX 22,7 / 30,3 / 35,2; Regeln 18 und 19 erfüllt) | Ursache 3, Testbefund 14: Das Beispiel soll die gewünschte Form zeigen, weil seine Übernahme dann erwünscht ist |
| 6 | Selbstprüfung | Frage 11 um L2 (konkretes Detail) ergänzt; neue Frage 12 zu S1–S5 | Konsistenz |
| 7 | Ablauf der Stunde (Einleitung) | Frage zu den Vermutungen und Ort des Stöber-Satzes an Website v4_25 angepasst | Konsistenz mit der Website |
| 8 | `meta.prompt_version` | `"system_2 v0.12"` | – |

Unverändert: Grundregeln, Brief (Anrede „Hallo <klasse>!“; die Website zeigt sie seit v4_25 als „Liebe <klasse>!“), Lesestufen und Satzbau-Ziele, L1, L3, L4, Bildfassung, Übersetzungen, Antwortbrief, Schema.

## Risiko

S1–S4 verlangen, umzustellen und umzuformulieren. Dabei kann leicht ein Zusammenhang entstehen, den das Profil nicht nennt. Beispiel aus der Vorbereitung dieser Fassung, aus dem Profil „Mama Muh“ abgeleitet: „Um ihn zu finden, braucht ihr ein Lösungswort.“ Das Profil nennt Briefe, Lösungswort und Bücherwurm, aber keinen Zusammenhang zwischen Lösungswort und Bücherwurm. Regel S4 und Selbstprüfung 12 sollen das verhindern. In der Auswertung von Lauf 13 ist es gezielt zu prüfen (Sachprüfung Satz für Satz gegen das Profil).

## Test: Lauf 13

| Merkmal | Wert |
| --- | --- |
| Programm / Lerngruppe | Mama Muh in der Bücherei / 4714 (wie Lauf 11b) |
| Modell, Plattform | Claude Sonnet 5.5, claude.ai, Testkonto, neuer Chat außerhalb eines Projekts, Memory aus, Denkaufwand „hoch“ (wie Lauf 11b) |
| Eingabe | Inhalt von `system_2_v0.12.md`, darunter die Eingabe nach `eingabe_2_vorlage.md`, in einer Nachricht |
| Nachforderung | keine (Entscheidung 13.11.2026) |
| Auswertung | Prüfregeln 1–19 (`validate08.py`, `stufen.py`); S1–S5 von Hand je Fassung und Abschnitt; Sachprüfung gegen das Programmprofil (S4); Vergleich mit Lauf 11b |
| Entscheidung | Lauf 13 ersetzt 11b als Material der Expertenbewertung nur, wenn er formal keine Fehler hat, S4 nicht verletzt und in der Durchsicht weniger generisch wirkt. Sonst bleibt 11b, und der Befund geht in 5.3 ein. |

## Ergebnis (30.11.2026)

Lauf 13 ist formal fehlerfrei und erfindet nichts, ist aber deutlich schlechter als Lauf 11b (Durchsicht A. Marx). Einzelheiten: `testlaeufe_system_2.md`, Lauf 13 und Befund 21.

| Regel | Wirkung in Lauf 13 |
| --- | --- |
| S1 konkreter Einstieg | formal erfüllt, aber durch unnatürliche Umstellung: „Aus dem Buch „Mama Muh und die Krähe“ kommt eine Geschichte.“, „Versteckte Briefe sucht ihr …“ (vorangestelltes Objekt, für ⭐ schwerer) |
| S2 ein Zeitwort | formal erfüllt; der Text bleibt eine Aufzählung („Außerdem …“ statt „Danach …“) |
| S3 Kinderwörter | „Präsentation“ entfällt, ersetzt durch die vom Prompt angebotene leere Formulierung: „Danach seht ihr noch mehr über die Bücherei.“ (sprachlich falsch, inhaltsleer) |
| S4 keine erfundenen Zusammenhänge | eingehalten; Nebenwirkung: Lösungswort und Briefe erscheinen als getrennte Programmpunkte |
| S5 Abwechslung | erfüllt |
| neues Beispiel | Satzbau übernommen („Ein Buch erzählt …“ nach „Eine Schatzkarte zeigt …“), vgl. Befund 14 |
| Lesestufen | Abstand kleiner (⭐⭐⭐ nach LIX leichter als ⭐⭐) |

Ursachen: (1) Die Stilregeln verlangen Umbauten, die das Profil inhaltlich nicht trägt; der Eindruck „generisch“ kommt aus der Eingabe, einer Liste von Tätigkeiten. (2) Mit der Zahl gleichzeitiger Vorgaben erfüllt das Modell die prüfbaren auf Kosten der sprachlichen Richtigkeit; die Prüfregeln erfassen Grammatik nicht. (3) Der Ausweg in S3 war selbst unscharf formuliert. Einschränkung: ein einzelner Lauf.
