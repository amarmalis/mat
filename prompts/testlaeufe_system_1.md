# Testläufe System Prompt 1 (Stufe 1: Vorbefüllung des Programmprofils)

## Bedingungen (alle Läufe)

| Merkmal | Wert |
| --- | --- |
| Plattform | Academic Cloud, Chat AI (GWDG) |
| Modell | Qwen3 30B A3B Instruct 2507 |
| System Prompt | nicht als System Prompt einstellbar; Inhalt von `system_1.md` am Anfang der ersten Nachricht |
| Temperatur | nicht eingestellt (Standard der Plattform, Wert unbekannt) |
| Prüfung | `werkzeuge/programm04.py --vorbefuellt --quelle` und redaktioneller Abgleich mit dem Quelltext |
| Quellen | Programmbeschreibungen der Stadtbibliothek Straubing (PDF, Canva, Stand 18.09.2024) |

## Läufe

| Nr. | Datum | Prompt | Programm | Eingabe | Ergebnis |
| --- | --- | --- | --- | --- | --- |
| 1 | 16.10.2026 | v0.1 | Auf den Spuren der Waldbewohner | PDF angehängt | PDF nicht gelesen. Titel, Inhalt, Orte, Ausleihe und 7 von 7 Belegen erfunden; Formatprüfung ohne Fehler. |
| 2 | 16.10.2026 | v0.1 | Auf den Spuren der Waldbewohner | nur URL | Inhaltlich wortgleich mit Lauf 1 (Ursache unklar: selber Chat oder niedrige Temperatur); kein Quelltext gelesen. |
| 3 | 16.10.2026 | v0.1 | Auf den Spuren der Waldbewohner | Text kopiert | Keine erfundenen Inhalte; 7 von 7 Belegen wörtlich. Fehler: unbelegte Schlüsse (`ausleihe` aus „Durchführbar in: Schule“, `orte` = „Bücherei“), `stoebern` und `erkunden` ohne Grundlage, `bibliothek` aus der Programm-ID, 2 Belege über 150 Zeichen. Quellenangaben weichen von der Eingabe ab (möglicherweise Reste früherer Läufe im selben Chat). |
| 4 | 17.10.2026 | v0.2 | Bibliotheksdetektive | Text kopiert, neuer Chat | Keine erfundenen Inhalte; Ort richtig (`true`); `ausleihe` bei „Ausleihmodalitäten kennen“ richtig `null`. Fehler: `stoebern` und `zuhoeren` ohne Grundlage, `orte` = Bibliotheksgebäude („Salzstadel“), thematische Rahmung („Krimi“) übersehen, Titel mit Zielgruppe, 1 Beleg umgestellt (nicht wörtlich), 1 Beleg über 150 Zeichen. |
| 5 | 17.10.2026 | v0.3 | Bibliotheksdetektive | wie Lauf 4, neuer Chat | `stoebern` nicht mehr gesetzt; Titel richtig; alle Belege wörtlich. Weiter fehlerhaft: `zuhoeren` und `gestalten` ohne Grundlage (Belege stützen sie nicht), `orte` = „Salzstadel“, thematische Rahmung übersehen, Rätsel nicht unter `taetigkeiten_weiteres`, 1 Beleg über 150 Zeichen. |
| 6 | 14.11.2026 | v0.3 | Mama Muh in der Bücherei (Stadtbücherei Düsseldorf; internes Konzept, 2 Seiten) | Text kopiert, neuer Chat; **abweichend Claude Sonnet 5.5** (claude.ai, Testkonto, Memory aus, Denkaufwand „hoch“) | Formatprüfung ohne Fehler; alle 6 Belege wörtlich, keine erfundenen Inhalte. `bibliothek`, `ausleihe`, `mitbringen` richtig `null` (Name nicht in der Quelle; „die Kinder, die ausleihen dürfen, können ausleihen“ sagt nicht, wie); `stoebern` nicht gesetzt. Mängel: Beleg für `taetigkeiten` stützt nur `erkunden`, nicht `zuhoeren` (Zuordnung inhaltlich richtig); „Teebeutel-Weitwurf“ als Tätigkeit, in der Quelle nur Material und Vorbereitung; `orte` = `null`, obwohl die Quelle die „Information“ nennt. Redaktionelle Prüfung (A. Marx, anstelle der Bibliothek): `bibliothek` ergänzt, `orte` = „Information“, Teebeutel-Weitwurf gestrichen, `lesetipps_vor_ort` als Setzung, Platzhalterfoto. Rohfassung in `programme/archiv/mama-muh_system1_lauf6_roh.json`. |

## Befunde

1. Ohne lesbaren Quelltext erfindet das Modell eine plausible Ausgabe, statt `null` zu setzen; auch die Belege sind erfunden. Die Formatprüfung erkennt das nicht, die Prüfung auf wörtliche Belege schon (Lauf 1: 7 von 7).
2. Mit Quelltext treten keine erfundenen Inhalte mehr auf, wohl aber Zuordnungs- und Schlussfehler: Ein echtes Zitat wird als Beleg für eine Angabe genutzt, die es nicht trägt. Das erkennt nur die redaktionelle Prüfung.
3. Die Regel gegen Schlussfolgerungen (v0.2) wirkte bei `ausleihe`; die Regeln zu `orte` und `stoebern` hielt das Modell nicht ein.
4. `stoebern` wurde in 2 von 2 Läufen mit Quelltext ohne Grundlage gesetzt. Folge: Ab v0.3 setzt Stufe 1 `stoebern` nie (die Formularoption ist inzwischen ganz gestrichen, siehe Nachtrag).
5. Die Längengrenze für Belege (150 Zeichen) wurde in allen Läufen mit Quelltext überschritten; das ist folgenlos (Warnung) und wird nicht weiter angepasst.
6. Wiederkehrende Fehler über Lauf 4 und 5 (gleiche Eingabe): Bibliotheksgebäude als `orte`, übersehene thematische Rahmung, Tätigkeiten ohne Beleg. Die unbelegten Tätigkeiten wechseln zwischen den Läufen (Lauf 4: `zuhoeren`, `stoebern`; Lauf 5: `zuhoeren`, `gestalten`): Die Ausgabe ist nicht deterministisch, ein Lauf je Version ist nur ein Einzelbefund.
7. Lauf 6 (Sonnet 5.5, zweites Programm): Mit einem leistungsstärkeren Modell bleiben erfundene Inhalte und unbelegte Schlüsse aus; es bleiben kleine Zuordnungsmängel (Beleg trägt nur einen Teil der Angabe, eine Tätigkeit aus der Materialliste, ein übersehener Ort). Die Prüfung durch die Bibliothek bleibt nötig. Die Plattformangabe in den Bedingungen gilt für die Läufe 1–5.

## Versionen

| Version | Datum | Änderung |
| --- | --- | --- |
| v0.1 | 16.10.2026 | erste Fassung |
| v0.2 | 17.10.2026 | nur Quelltext zählt; keine Schlüsse; Regel bei fehlendem Quelltext; Feld `findet_in_bibliothek_statt`; `orte` ohne die Bibliothek selbst; `katalog` eng gefasst; Beleglänge betont |
| v0.3 | 17.10.2026 | `stoebern` wird von Stufe 1 nie gesetzt. Festgeschrieben: keine weitere Anpassung an einzelne Testquellen. |
| v0.4 | 30.11.2026 | Schema 0.5: neue Felder `besonderes` (Kern des Programms für Kinder) und `erlebnisse` (Stichpunkte, nur was die Kinder vorher wissen dürfen), mit Belegen. Folge aus Testbefund 21 zu System Prompt 2 (generische Sachtexte, weil das Profil nur den Ablauf enthält). Sonst unverändert; nicht eigens getestet. Im Profil „Mama Muh in der Bücherei“ hat A. Marx die Felder anstelle der Bibliothek ausgefüllt. |

Nachtrag 17.10.2026: Die Formularoption „stöbern“ (3.1) ist gestrichen, weil Stöberzeit ohnehin Voraussetzung ist; `stoebern` ist kein zulässiger Wert mehr. Der Satz zu `stoebern` in v0.3 bleibt unverändert stehen (wirkungsgleich), damit die getestete Fassung nicht verändert wird.
