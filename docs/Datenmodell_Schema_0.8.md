# Datenmodell: Programm, Lerngruppe, Material (Schema 0.8)

Stand: 02.12.2026 · Website v4_27 · Programmprofil Schema 0.5 · Prompt system_1 v0.4, system_2 v0.14 (aktuell) · evaluiertes Material: 4714 (Lauf 16, Prompt v0.14)

Das Datenmodell legt drei Datenstrukturen des Prototyps fest: das Programmprofil (Bibliotheksformular als JSON, Schema 0.5), das Lerngruppenprofil (Lehrkraft-Formular als JSON, Schema 0.4) und das Material (Ausgabe von LLM-Aufruf 2, **Schema 0.8**). Grundlage ist das Konzept „Vorbereitungsmaterial (Variante 5+1)“ vom 30.10.2026 mit der Änderung vom 31.10.2026 (Sachtext statt Geschichte). Frühere Fassungen liegen als `docs/Datenmodell_Schema_0.5.md` (verzweigte Geschichte), `docs/Datenmodell_Schema_0.6.md` (lineare Geschichte mit 4 Abschnitten) und `docs/Datenmodell_Schema_0.7.md` (lineare Geschichte mit 3 Abschnitten) im Repository.

## Materialien im Prototyp

| ID | Programm | Bibliothek | Klasse | Erzeugt | Rolle |
| --- | --- | --- | --- | --- | --- |
| **4714** | Mama Muh in der Bücherei | Stadtbücherei Düsseldorf | 4a | Lauf 16, Claude Sonnet 5.5, Prompt v0.14, Programmprofil 0.5, 01.12.2026 (vorher: Lauf 15, Prompt v0.13; bis 30.11.: Lauf 11b, Prompt v0.9) | **Referenzprogramm; Gegenstand der Expertenbewertung** |
| 4713 | Bibliotheksdetektive | Stadtbibliothek Straubing | 3b | Lauf 10b, Claude Sonnet 5.5, Prompt v0.9, 13.11.2026 | Entwicklungsprogramm |

Beide Dateien sind unveränderte Rohfassungen (ohne Nachforderung, ohne Korrektur durch die Lehrkraft). Aufruf: `index.html?id=<ID>#<Ansicht>` mit den Ansichten `klasse`, `tablet`, `suchkarte`, `lehrkraft`.

## Entwicklung des Material-Schemas

**Material-Schema 0.6 (30.10.2026):** Die verzweigte Geschichte (7 Knoten, 8 Enden, Optionen, Fundstücke) entfällt. Neu sind eine lineare Geschichte mit 4 Abschnitten, der Rahmen des Antwortbriefs und Übersetzungen der Geschichte in die Familiensprachen. Teamnamen und Absendetext entfallen. Grund: Läufe 4 und 5 von System Prompt 2 (Testbefunde 6 und 7 im Testprotokoll).

**Material-Schema 0.7 (30.10.2026):** 3 statt 4 Abschnitte (der Abschnitt „Hinweis“ mit Rätsel entfällt); `plan.hinweis` entfällt, `plan.motiv` ist Pflicht. Grund: Läufe 6 und 7 (Testbefunde 8 und 9).

**Material-Schema 0.8 (31.10.2026):** Die Geschichte entfällt ganz; an ihre Stelle tritt ein Sachtext „Das erwartet euch“ mit einem oder zwei Abschnitten, in denselben Varianten (Lesestufen, Bildfassung) und mit Übersetzungen. `plan`, `geschichte` und `suchkarte` entfallen (der Titel der Karte, jetzt „Lesefutter-Karte der <Klasse>“, ist fest in der Website), neu ist `sachtext` mit `quellen` und `abschnitte`. Fridos Brief wird kürzer (höchstens 400 Zeichen), verrät den Ablauf des Besuchs nicht und enthält keine erfundene Handlung. Grund: Lauf 8 und die Durchsicht am 31.10.2026 (Testbefund 11).

**Ergänzungen ohne neue Schema-Nummer:**
- Prompt v0.9 (09./10.11.2026, Website v4_21): optionale Rahmenfelder `rahmen.lesetipps` und `rahmen.bilder[].nachweis`.
- Website v4_24 / Prompt v0.11 (14.11.2026): `rahmen.lesetipps` und `programmprofil.lesetipps_vor_ort` entfallen; Zusatzfrage ⭐⭐⭐ und Stöber-Satz stehen fest in der Website (siehe „Feste Texte der Website“). Prompt v0.10 wurde verworfen (Lauf 12).
- Website v4_25 (29.11.2026): keine Änderung am Schema. Darstellung: Anrede des Briefs als „Liebe <klasse>!“, Phase 2 am Whiteboard auf zwei Seiten („Lesen“, „Lesefutter-Karte“), Stöber-Satz am Tablet auf eigener Seite nach dem Sachtext, Schlussseite nach „Fertig“ (siehe „Feste Texte der Website“).

## Dateien

| Datei | Inhalt | Entsteht durch |
| --- | --- | --- |
| `programme/<programm>.json` | Programmprofil der Bibliothek | Bibliotheksformular; Stufe 1 füllt vor, die Bibliothek prüft |
| `lerngruppen/<ID>.json` | Angaben der Lehrkraft | Lerngruppen-Formular (von Hand im Prototyp) |
| `materialien/<ID>.json` | Material: Fridos Brief, Sachtext, Rahmen des Antwortbriefs, Übersetzungen des Sachtexts | LLM-Aufruf 2 (Stufe 2) |
| `assets/interview/de.json` | Wortlaut des Interviews (Fassungen „lang“ für ⭐⭐/⭐⭐⭐ und „kurz“ für ⭐), Themenlisten, Beschriftung der Lesefutter-Karte, Stöber-Satz (`sachtext.stoebern`, `sachtext.stoebern_uebersetzt`), Titel der Seite „Eure Lesefutter-Karte“ (`karte_start`), Zusatzfrage ⭐⭐⭐ (`lesetipp`), Abschluss (`abschluss`) und Schlussseite (`schluss`) | von Hand |
| `assets/interview/<sprache>.json` | dieselbe Struktur in einer Familiensprache | einmal je Sprache übersetzt (KI-gestützt), unabhängig vom Material; **noch keine vorhanden** (`uk`, `ur`, `pt` fehlen, geprüft 29.11.2026) |
| `assets/pictos/liste.json` | erlaubte Piktogramme: ID und Wort | von Hand, je Programm ergänzt |
| `assets/pictos/<ID>.png` | Piktogramm-Dateien (ARASAAC) | von Hand von arasaac.org |

Die Sprachfassung als eigene Materialdatei (`<ID>.<sprache>.json`, bis 0.5) entfällt. Übersetzt wird nur der Sachtext, und zwar innerhalb der Materialdatei. Interviewfragen und Themen sind fest und werden deshalb nur einmal je Sprache übersetzt.

## Lerngruppen-Datei

Schema 0.4.

| Feld | Typ | Formularfeld | Werte |
| --- | --- | --- | --- |
| `schema_version` | Text | – | `"0.4"` |
| `programm` | Text | 1.1 | Dateiname des Programmprofils ohne Endung |
| `klasse` | Text | 2.1 | z. B. `"4a"`, höchstens 30 Zeichen |
| `tablets` | Zahl | 2.2 | ganze Zahl ab 1; ein Tablet je Paar |
| `jahrgaenge` | Liste | 2.3 | mindestens ein Wert aus 1, 2, 3, 4 |
| `lesestufen` | Liste | 3.1 | mindestens ein Wert aus `stufe1` (⭐), `stufe2` (⭐⭐), `stufe3` (⭐⭐⭐) |
| `kaum_deutsch` | ja/nein | 3.2 | `true` oder `false` |
| `sprachen` | Liste | 3.3/3.4 | Sprachcodes, leer bei „nein“: `ar`, `bg`, `en`, `es`, `fa`, `it`, `pl`, `pt`, `ro`, `ru`, `tr`, `uk`, `ur` (`pt` und `ur` ergänzt am 14.11.2026 für Lerngruppe 4714) |
| `foerder` | Objekt | 4.1/4.2 | Anzahl je Bedarf, 0 = nicht angekreuzt: `sehen`, `lernen`, `sprache`, `motorik` |

**Ableitungsregeln** (gelten für Prompt, Website und Prüfung gleichermaßen)

1. Varianten des Sachtexts = `lesestufen`; dazu `stufe1`, wenn `foerder.lernen` oder `foerder.sprache` größer 0 ist; dazu `bild`, wenn `kaum_deutsch` = `true` ist oder `jahrgaenge` 1 oder 2 enthält.
2. `wortbilder` sind Pflicht, wenn `foerder.lernen` oder `foerder.sprache` größer 0 ist.
3. Je Eintrag in `sprachen` enthält das Material eine Übersetzung des Sachtexts, und zwar der einfachsten vorhandenen Stufe (in der Regel `stufe1`).
4. `foerder.sehen` größer 0 → das Tablet bietet den Knopf „Große Schrift“ an, und zwar nur auf Seiten mit Fließtext (Start, Sachtext, Lesefutter-Karte, Rollen, Lesetipp, Karte holen, Übertragen, Abschluss); nicht auf den Auswahlseiten (Buchart, Themen, Format), beim Rollentausch und auf der Schlussseite (seit v4_26). Der gewählte Modus bleibt beim Weiterblättern erhalten.
5. `foerder.motorik`: keine eigene Wirkung; die Lesefutter-Karte besteht ohnehin nur aus Kreuzen.
6. Die Vorlesefunktion zeigt die Website nur in `stufe1` (⭐).
7. Enthält `lesestufen` den Wert `stufe3`, zeigen Tablet und Lesefutter-Karte die Zusatzfrage ⭐⭐⭐ (seit v4_24).

**Beispiel** (`lerngruppen/4714.json`)

```json
{
  "schema_version": "0.4",
  "programm": "mama-muh-in-der-buecherei",
  "klasse": "4a",
  "tablets": 6,
  "jahrgaenge": [4],
  "lesestufen": ["stufe1", "stufe2", "stufe3"],
  "kaum_deutsch": false,
  "sprachen": ["ur", "pt"],
  "foerder": {"sehen": 1, "lernen": 2, "sprache": 0, "motorik": 0}
}
```

Daraus folgen die Varianten `stufe1`, `stufe2`, `stufe3` (keine Bildfassung, weil `kaum_deutsch` = `false` und Jahrgang 4), Wortbilder (wegen Förderbedarf Lernen), Übersetzungen der `stufe1`-Fassung auf Urdu und Portugiesisch, Großdruck (wegen Förderbedarf Sehen) und die Zusatzfrage ⭐⭐⭐.

## Programmprofil-Datei

Schema 0.5 (30.11.2026): wie Schema 0.4 (Felder, Pflichtangaben, Belege und Prüfung mit `programm04.py` wie in der Fassung 0.5 des Datenmodells beschrieben), dazu zwei optionale Felder. `programm04.py` prüft 0.4 und 0.5 und warnt, wenn beide neuen Felder fehlen. Das Profil „Mama Muh in der Bücherei“ ist auf 0.5 umgestellt, „Bibliotheksdetektive“ bleibt 0.4 (Feld `worum_geht_es` enthält dort bereits die Rahmenhandlung).

| Feld | Formular | Inhalt | Regel |
| --- | --- | --- | --- |
| `besonderes` | 2.5 „Das Besondere an Ihrem Programm“ | was das Programm für Kinder einzigartig macht | ein Satz, höchstens 200 Zeichen; optional |
| `erlebnisse` | 2.6 „Das erleben die Kinder“ | Figuren, Geschichten, Rätsel, was die Kinder selbst tun | 2–6 Stichpunkte, je höchstens 120 Zeichen; nur, was die Kinder vor dem Besuch wissen dürfen; optional |

Grund: Testbefund 21. Ohne diese Angaben zählt der Sachtext den Ablauf aus `worum_geht_es` auf; Stilregeln im Prompt beheben das nicht (Lauf 13). Stufe 1 (System Prompt 1 v0.4) füllt die Felder aus den Unterlagen vor; die Gewichtung und die Entscheidung, was verraten werden darf, liegen bei der Bibliothek. System Prompt 2 (ab v0.13) beginnt Abschnitt 1 des Sachtexts mit `besonderes`.

Für Variante 5+1 sind außerdem zwei Gruppen von Feldern wichtig:

| Feld | Bedeutung in 5+1 |
| --- | --- |
| `worum_geht_es`, `buch_oder_thema`, `taetigkeiten`, `taetigkeiten_weiteres`, `orte` | Grundlage für Brief, Sachtext und Rahmen des Antwortbriefs |
| `ausleihe`, `mitbringen` | `ausleihe`: `klassenausweis` (über die Lehrkraft mit Schulausweis), `eigener_ausweis` (Kinder einzeln), `nein` oder `null` (keine Angabe). Ein Wert außer `null` setzt voraus, dass die Bibliothek ihn in Stufe 1 bestätigt hat; das Material verspricht eine Ausleihe nur bei `klassenausweis` oder `eigener_ausweis`. `null` meldet `programm04.py` als fehlende Pflichtangabe. In beiden Profilen des Prototyps ist `ausleihe` `null`; das Material nennt die Frage deshalb in der Lückenliste. |

Das Feld `lesetipps_vor_ort` (v0.9) entfällt seit v4_24/v0.11.

Weiterhin gesetzt, nicht abgefragt: Das Programm findet in der Bibliothek statt, und die Klasse hat Zeit zum Suchen oder Stöbern. Die Mailadresse der Bibliothek kommt in der echten Anwendung aus BipaMap.NRW und steht nicht im Profil; im Prototyp zeigt die Website nur eine Vorschau der Mail.

## Material-Datei (Schema 0.8)

Aufbau: `meta`, `rahmen` (setzt das System), `generiert` (erzeugt das Modell).

### Übersicht `generiert`

| Feld | Inhalt | Regel |
| --- | --- | --- |
| `brief` | Fridos Brief an die Klasse | `text` höchstens 400 Zeichen, drei Teile durch Zeilenumbruch getrennt: „Hallo <klasse>!“, Hauptteil, „euer Frido“; wird gemeinsam vorgelesen, keine Varianten; verrät den Ablauf des Besuchs nicht; `quellen` = genutzte Felder |
| `bibliotheksblick` | Foto der Bibliothek | genau `[{"bild": 0, "quellen": ["programmprofil.foto"]}]` |
| `sachtext` | „Das erwartet euch“: was beim Besuch passiert | `quellen` (genutzte Felder, mindestens eines), `abschnitte` (1 oder 2) |
| `uebersetzungen` | Sachtext in den Familiensprachen | je Sprachcode so viele Texte wie Abschnitte (Ableitungsregel 3); fehlt, wenn `sprachen` leer ist |
| `wortbilder` | Piktogramme zu Schlüsselwörtern | Pflicht nach Ableitungsregel 2 |
| `antwortbrief` | Rahmen des Antwortbriefs der Klasse | siehe unten |
| `luecken` | fehlende Angaben im Programmprofil | Liste kurzer Sätze an die Lehrkraft, ohne Fachbegriffe und Feldnamen (ab v0.9), leer = `[]` |

### Sachtext

`sachtext.abschnitte` ist eine Liste mit einem oder zwei Einträgen: 1 „Was passiert beim Besuch?“, 2 (nur wenn das Profil genug hergibt) „Wo seid ihr, und was gibt es noch?“. Jeder Eintrag hat ein Variantenfeld `text`. Der Sachtext ist sachlich, spricht die Kinder mit „ihr“ an und hat keine erzählende Figur; jede Aussage stammt aus dem Programmprofil. Nach dem letzten Abschnitt zeigt das Tablet den festen Stöber-Satz auf einer eigenen Seite (siehe unten); er ist nicht Teil der Materialdatei.

| Variante | Regel |
| --- | --- |
| `stufe1` (⭐) | höchstens 180 Zeichen |
| `stufe2` (⭐⭐) | höchstens 300 Zeichen |
| `stufe3` (⭐⭐⭐) | höchstens 450 Zeichen |
| `bild` | Bildfolge, 1–4 Einträge |

### Übersetzungen

`uebersetzungen` ist ein Objekt: Schlüssel = Sprachcode aus `sprachen`, Wert = `{"stufe": "<übersetzte Stufe>", "abschnitte": [je Abschnitt ein Text]}`. Übersetzt wird die einfachste vorhandene Stufe (Ableitungsregel 3). Längengrenzen gelten als Warnung, weil Übersetzungen länger ausfallen können. Das Tablet zeigt unter dem deutschen Text je Sprache einen Knopf mit dem Namen auf Deutsch und in der Sprache (z. B. „Urdu · اردو“, „Portugiesisch · Português“); die Lehrkraftansicht vermerkt „maschinell übersetzt, nicht geprüft“.

### Antwortbrief

`antwortbrief` enthält feste Textteile; die Website setzt die Vermutungen und Fragen der Klasse als Listen dazwischen. Das Modell schreibt keine Vermutungen oder Fragen selbst.

| Feld | Inhalt | Länge |
| --- | --- | --- |
| `anrede` | z. B. „Liebe Stadtbücherei Düsseldorf,“ | höchstens 80 |
| `einleitung` | wer die Klasse ist und worauf sie sich freut, mit Bezug zum Programm | höchstens 300 |
| `vor_vermutungen` | Überleitung zur Liste der Vermutungen | höchstens 120 |
| `vor_fragen` | Überleitung zur Liste der Fragen | höchstens 120 |
| `schluss` | Abschluss mit Bezug zum Programm | höchstens 200 |
| `gruss` | z. B. „Bis bald, eure 4a“ | höchstens 60 |

In der Stunde zeigt die Website den zusammengesetzten Brief in einem bearbeitbaren Feld. Fehlt eine der beiden Listen, lässt sie die zugehörige Überleitung weg.

### Feste Texte der Website (seit v4_24)

Programmunabhängige Teile schreibt die Website, nicht das Modell (Entscheidung 14.11.2026, Testbefund 19):

- **Stöber-Satz:** seit v4_25 auf einer eigenen Tablet-Seite „Eure Lesefutter-Karte“ direkt nach dem Sachtext und vor dem Interview (v4_24: unter dem letzten Abschnitt des Sachtexts). Texte aus `assets/interview/de.json`: `sachtext.stoebern` in drei Fassungen (`stufe1`–`stufe3`), `sachtext.stoebern_uebersetzt` je Sprache (`pt`, `uk`, `ur`), Seitentitel `karte_start.titel`. Der Versuch, ihn vom Modell schreiben zu lassen (v0.10, Lauf 12), wurde verworfen. Der Satz stellt den Bezug zum Lesen her (L1): Der Sachtext beschreibt nur das Programm und muss keinen Lesebezug enthalten; im Ablauf des Tablets folgt der Lesebezug unmittelbar auf den Sachtext. Grund für die eigene Seite: Sie trennt „was beim Besuch passiert“ (Sachtext) von „was ihr selbst tut“ (Lesefutter-Karte) und leitet zum Interview über; die Einleitung des Interviews wiederholt den Satz deshalb nicht mehr (`rollen.stufeN.intro`, gekürzt).
- **Anrede des Briefs:** Der Prompt schreibt „Hallo <klasse>!“ wortgenau vor, Prüfregel 5 prüft es. Seit v4_25 zeigt die Website die Anrede als „Liebe <klasse>!“, so wie sie den Gruß „euer Frido“ als „Euer Frido“ zeigt. Das Material bleibt unverändert; geändert wird nur die Darstellung eines festen, nicht vom Modell formulierten Teils.
- **Schlussseite:** Seit v4_25 führt „Fertig“ nach dem Abschluss zu einer Schlussseite: „Ihr seid fertig! Gleich geht es gemeinsam weiter.“ Danach geht es am Whiteboard mit Phase 3 weiter. Für das nächste Paar wird die Seite neu geladen; das Tablet speichert nichts (v4_24: „Fertig“ setzte sofort auf die Wahl der Lesestufe zurück, was wie ein Fehler wirkte). Texte: `abschluss`, `schluss`.
- **Phase 2 am Whiteboard:** seit v4_25 zwei Seiten statt einer („Euer Weg zur Lesefutter-Karte“ mit vier Schritten): „Lesen“ (Titel „Das erwartet euch in der Bibliothek“; 1 zu zweit zusammensetzen, 2 Code scannen mit QR-Code, 3 Lesestufe wählen) und „Lesefutter-Karte“ (1 gegenseitig interviewen, 2 Karte ausfüllen; Bild der Karte, „Die Karte nehmt ihr mit in die Bibliothek.“). Gewählt aus drei Skizzen (Variante A). „und lest“ entfällt bei Schritt 3, damit die Seite schwächere Leserinnen und Leser nicht abschreckt.
- **Frage zu den Vermutungen (Whiteboard):** seit v4_25 „Was denkt ihr: Was macht ihr beim Besuch in der Bücherei?“ (v4_24: „Was erwartet euch beim Besuch? Was vermutet ihr?“), fest in `index.html` (`FRAGE_BIBLIOTHEK`).
- **Zusatzfrage ⭐⭐⭐:** Hat die Lerngruppe ⭐⭐⭐ gewählt, stellt das Tablet in dieser Stufe nach Frage 3 die Zusatzfrage, was die Kinder gern lesen (Antwort mündlich); beim Übertragen kommt ein Schritt dazu, die Lesefutter-Karte hat die Zeile „Das lese ich gern“. Beim Besuch fragen die Kinder mit der Karte nach Lesetipps. Die Wünsche gehen nicht über den Antwortbrief; die Bibliothek bereitet nichts vor. Texte: `assets/interview/de.json`, Schlüssel `lesetipp` (`frage`, `hinweis`, `schritt`, `karte`). Vorausgesetzt ist, dass in der Stöberzeit jemand ansprechbar ist.

**Stand v0.9 (historisch):** Die Zusatzfrage hing von `programmprofil.lesetipps_vor_ort` (`true`/`false`/`null`) ab, das als `rahmen.lesetipps` (`true`/fehlt) ins Material übernommen wurde. Material aus v0.9 – also 4713 und die archivierte Fassung von 4714 aus Lauf 11b – enthält `rahmen.lesetipps: true` noch. Die Website v4_24 liest das Feld nicht mehr; es ist wirkungslos und wird von Prüfregel 16 nicht beanstandet.

### Bildnachweis zum Foto (ergänzt 09.11.2026, Website v4_21)

Ein Eintrag in `rahmen.bilder` (und `foto` im Programmprofil) darf zusätzlich `nachweis` enthalten: `{"text", "titel", "urheber", "quelle", "lizenz", "lizenz_url", "hinweis"}`. Die Website zeigt `text` klein unter dem Foto und den vollständigen Nachweis in der Lehrkraftansicht unter „Bildnachweise und Lizenzen“. Das Feld ist optional, wird nicht vom Modell erzeugt und vom Validator nicht geprüft; es stammt aus dem Programmprofil (Angabe der Bibliothek). Im Prototyp ist es von Hand nachgetragen, weil das Foto ein Platzhalter unter CC BY 2.0 ist.

### Bild-Einträge und Wortbilder

Unverändert gegenüber 0.5: Bild-Eintrag `{"picto", "wort", "suchwort"}`; `picto` aus der Liste oder `null` mit `suchwort`; `wort` genau ein Wort, höchstens 15 Zeichen. `wortbilder`: 1–20 Einträge; jedes `wort` kommt in mindestens einem `stufe1`-Text des Sachtexts vor. Das Tablet zeigt ein Wortbild nur, wenn `assets/pictos/<ID>.png` vorhanden ist; Einträge mit `picto: null` zeigt es nicht.

### Meta

`schema_version` = `"0.8"`, `lerngruppe`, `erzeugt_von`, `prompt_version` (`"system_2 v0.8"`, `"system_2 v0.9"`, `"system_2 v0.10"`, `"system_2 v0.11"`, `"system_2 v0.12"`, `"system_2 v0.13"` bzw. `"system_2 v0.14"`), `erzeugt_am`, `hinweis`.

### Entfallen gegenüber früheren Fassungen

`geschichte.knoten`, `geschichte.enden`, Optionen, Fundstücke, Symbole der Optionen, `teamnamen`, `absenden_text`, Sprachfassung als eigene Datei (0.6); Abschnitt „Hinweis“ und `plan.hinweis` (0.7); `geschichte` und `plan` insgesamt (0.8); `rahmen.lesetipps` (v4_24, siehe oben). Der Rucksack als Sammelbehälter entfällt im Konzept; Frido überbringt nur den Antwortbrief.

### Beispiel (`materialien/4714.json`, verkürzt)

```json
{
  "meta": {"schema_version": "0.8", "lerngruppe": "4714", "erzeugt_von": "Claude Sonnet 5.5", "prompt_version": "system_2 v0.14", "erzeugt_am": "2026-12-01", "hinweis": null},
  "rahmen": {"_herkunft": "P", "klasse": "4a", "bibliothek": "Stadtbücherei Düsseldorf", "programmtitel": "Mama Muh in der Bücherei",
    "bilder": [{"datei": "bilder/bibliothek_kinderbereich.jpg", "beschreibung": "Kinderbereich einer Bibliothek mit Regenbogenteppich, Sitzhockern und Bilderbuchregalen", "nachweis": {"text": "Foto: Libraries Team, CC BY 2.0, Ausschnitt", "…": "…"}}]},
  "generiert": {
    "_herkunft": "G",
    "brief": {"text": "Hallo 4a!\n<…>\neuer Frido", "quellen": ["lerngruppe.klasse", "programmprofil.bibliothek", "programmprofil.titel"]},
    "bibliotheksblick": [{"bild": 0, "quellen": ["programmprofil.foto"]}],
    "sachtext": {
      "quellen": ["programmprofil.besonderes", "programmprofil.erlebnisse", "programmprofil.titel", "programmprofil.worum_geht_es", "programmprofil.buch_oder_thema", "programmprofil.taetigkeiten_weiteres"],
      "abschnitte": [
        {"text": {"stufe1": "<…>", "stufe2": "<…>", "stufe3": "<…>"}},
        {"text": {"stufe1": "<…>", "stufe2": "<…>", "stufe3": "<…>"}}
      ]
    },
    "uebersetzungen": {"ur": {"stufe": "stufe1", "abschnitte": ["<…>", "<…>"]}, "pt": {"stufe": "stufe1", "abschnitte": ["<…>", "<…>"]}},
    "wortbilder": [{"picto": 3065, "wort": "Bibliothek"}, {"picto": null, "wort": "Tablet", "suchwort": "Tablet"}, "…"],
    "antwortbrief": {"anrede": "Liebe Stadtbücherei Düsseldorf,", "einleitung": "<…>", "vor_vermutungen": "<…>", "vor_fragen": "<…>", "schluss": "<…>", "gruss": "Bis bald, eure 4a"},
    "luecken": ["<…>", "<…>"]
  }
}
```


## Prüfregeln (Schema 0.8)

Drei Zustände: erfüllt, Warnung, Fehler. Dieselben Regeln prüfen die Lehrkraftansicht (`index.html`, Bereich „Für die Entwicklung“) und `werkzeuge/validate08.py` (Aufruf aus dem Hauptordner: `python3 werkzeuge/validate08.py materialien/<ID>.json`); die Kennwerte für Regel 18 und die Leitlinie für Regel 19 liefert `werkzeuge/stufen.py`. Ältere Schemata prüfen `werkzeuge/validate07.py` (0.7) und `werkzeuge/validate04.py` (0.5).

| Nr. | Regel | Bei Verstoß |
| --- | --- | --- |
| 1 | `meta.schema_version` ist `"0.8"` | Fehler |
| 2 | `meta.lerngruppe` stimmt mit der geladenen Lerngruppe überein | Warnung |
| 3 | Rahmendaten vollständig; jedes Bild hat Datei und Beschreibung | Fehler |
| 4 | Brief vorhanden, höchstens 400 Zeichen | Fehler |
| 5 | Brief beginnt mit „Hallo <klasse>!“ und endet mit „euer Frido“ (Groß- und Kleinschreibung egal; die Website zeigt die Anrede seit v4_25 als „Liebe <klasse>!“ und die Grußzeile als „Euer Frido“) | Warnung |
| 6 | Blick in die Bibliothek: genau 1 Bild | Fehler |
| 7 | Sachtext mit 1 oder 2 Abschnitten und mindestens einer Quelle | Fehler |
| 8 | Jedes Variantenfeld enthält genau die Varianten aus Ableitungsregel 1 | Fehler |
| 9 | Längengrenzen der Abschnitte eingehalten | Fehler |
| 10 | Bildfolgen: 1–4 Einträge; Bild-Eintrag nach den Regeln aus 0.5 (Wort, Liste, `suchwort`) | Fehler bzw. Warnung bei `picto: null` mit `suchwort` |
| 11 | `wortbilder` vorhanden, wenn Ableitungsregel 2 greift; jedes Wort steht in einem `stufe1`-Text | Fehler bzw. Warnung |
| 12 | Je Sprachcode der Lerngruppe eine Übersetzung mit so vielen Texten wie Abschnitten; keine Übersetzung ohne Sprachcode | Fehler |
| 13 | Übersetzungen innerhalb der Längengrenzen der übersetzten Stufe | Warnung |
| 14 | `antwortbrief`: alle 6 Felder vorhanden, Längengrenzen eingehalten | Fehler |
| 15 | `luecken` vorhanden | Fehler |
| 16 | Keine Felder aus früheren Schemata (`geschichte`, `plan`, `teamnamen`, `absenden_text`) | Fehler |
| 17 | Tablets mindestens so viele wie Varianten | Warnung (organisatorisch) |
| 18 | Lesestufen unterscheiden sich messbar (heuristische Zielwerte: ⭐ höchstens 8 Wörter je Satz, keine Nebensätze; ⭐⭐ mind. 1 Wort je Satz mehr als ⭐, höchstens jeder dritte Satz mit Nebensatz; ⭐⭐⭐ mind. 2 Wörter je Satz mehr als ⭐⭐, mind. jeder dritte Satz mit Nebensatz; LIX steigt von ⭐ zu ⭐⭐ um mind. 2, von ⭐⭐ zu ⭐⭐⭐ um mind. 3). Einen Überarbeitungsauftrag kann `stufen.py` erzeugen; in den Testläufen wird nicht nachgefordert (Ausblick API-Fassung). Nur in der Entwicklung sichtbar. | Warnung |
| 19 | Leitlinie Lesemotivation in Sachtext, Brief und Antwortbrief-Rahmen: L2 Abschnitt 1 endet mit einer Frage; L3 keine kontrollierende Sprache (auch Brief und Antwortbrief-Rahmen); L4 keine Schul- oder Prüfungswörter (auch Brief). L1 (Lesebezug) wird seit v4_24 nicht mehr im Material geprüft: Den Lesebezug stellt der feste Stöber-Satz der Website her, seit v4_25 auf eigener Seite direkt nach dem Sachtext. Prüfung mit Wortlisten; nur in der Entwicklung sichtbar. | Warnung |

**Ohne geladene Lerngruppe** (JSON nur eingefügt): Regel 8 prüft, dass alle Variantenfelder dieselben Varianten enthalten; die Regeln 2, 11 (Pflicht), 12 (Abgleich mit der Lerngruppe) und 17 entfallen.

**Ergebnis für 4714, Lauf 16 (01.12.2026):** kein Fehler. Warnungen:
- Regel 18: ⭐⭐⭐ nach LIX nicht deutlich schwerer als ⭐⭐ (27,9 / 36,8 / 38,5; Anstieg 1,7 statt 3). Wörter je Satz 6,1 / 7,8 / 10,9 und Nebensätze 0 / 0 / 43 % erfüllen die Ziele;
- Piktogramme: 3 Wortbilder ohne Piktogramm (Tablet, Familie, Bücherwurm); Datei `24829` (Rätsel) liegt im Repository (aus einem früheren Lauf).

Die Regeln E1–E5 für ⭐ (Prompt v0.14) prüft kein Werkzeug; Prüfung durch Durchsicht (Testbefund 23).

**Ergebnis für 4714, Lauf 15 (30.11.2026):** kein Fehler; Regel 18 erfüllt (Wörter je Satz 5,8 / 7,3 / 11,6; Nebensätze 0 / 0 / 43 %; LIX 28,2 / 33,1 / 40,0). Warnungen:
- Piktogramme: 5 Wortbilder ohne Piktogramm (Lösungswort, Tablets, Bilderbuchkino, Bücherwurm, Rallye);
- Regel 13: Übersetzungen länger als 180 Zeichen (ur 216/191, pt 192/188);
- Regel 19, L4: „lernt … kennen“ (aus dem Profil). Fehlalarm der Wortliste: „kennenlernen“ ist kein Schulwort.

Zum Vergleich Lauf 11b (Prompt v0.9, bis 30.11. Material der Befragung): Regel 18 knapp verfehlt (LIX ungerundet 31,25 → 34,15, Anstieg 2,90 statt 3); `validate08.py`/`stufen.py` meldeten dort fälschlich „erfüllt“, weil sie gerundete Werte vergleichen (siehe Offene Punkte).

## Offene Punkte

- Längengrenzen der Abschnitte (180/300/450) und des Briefs (400) sind Setzungen.
- Piktogramme für 4714 (Lauf 16): Datei `24829` (Rätsel) liegt bereits im Repository; `8346` (Geschichte) und `16907` (erkunden) seit v4_25. 3 Wortbilder haben kein Piktogramm in der Liste (Tablet, Familie, Bücherwurm); das Tablet zeigt 7 der 10 Wortbilder. Ändern ließe sich das nur im Material, das dann keine Rohfassung mehr wäre. Ausnahme Biber (7055): Die Website zeigt dafür die Frido-Figur (`assets/biber/biber-kopf.svg`); `7055.png` ist nicht nötig.
- `assets/interview/<sprache>.json`: keine Übersetzung des Interviews vorhanden. Ohne Datei bietet das Tablet im Interview keine Sprachwahl an; übersetzt sind nur Sachtext und Stöber-Satz.
- `werkzeuge/stufen.py`: Der Überarbeitungsauftrag nennt L1 noch als Regel, obwohl Regel 19 L1 nicht mehr prüft. Die Wortliste zu L4 erfasst „kennenlernen“ als Schulwort (Fehlalarm).
- Regel 18: `index.html` und `stufen.py` vergleichen gerundete LIX-Werte und runden unterschiedlich (JavaScript `Math.round`, Python `round`); bei Werten auf ,x5 weichen die Meldungen ab, bei 4714 meldet Python fälschlich „erfüllt“. Abhilfe: ungerundete Werte vergleichen, nur für die Anzeige runden.
- `programm04.py` meldet für `mama-muh-in-der-buecherei` die fehlende Pflichtangabe `ausleihe` (Fehler); gewollt, weil die Quelle die Ausleihe nicht beschreibt.
- Datenmodell, Prompts und Prüfwerkzeuge werden von Hand gleich gehalten.

## Umsetzungsstand

**31.10.2026:** Prompt v0.8 und Schema 0.8 spezifiziert; `index.html` und `werkzeuge/validate08.py` auf Schema 0.8 umgestellt. Material aus Lauf 8 (Schema 0.7) in `materialien/archiv/`.

**13.11.2026:** Prompt v0.9 mit Lauf 10 getestet. `materialien/4713.json` ist die unveränderte Ausgabe von Lauf 10b (Claude Sonnet 5.5); archiviert sind Lauf 9 (bearbeitet), Lauf 10a (Qwen, nicht bestanden) und Lauf 10b (roh) in `materialien/archiv/`. Piktogramm-Liste um 12 Wörter erweitert (59 Einträge). Die Lehrkraftansicht zeigt nur, was für die Stunde nötig ist (Ablauf, Vor dem Besuch klären, Durchsicht und Korrektur, Bildnachweise); Prüfung, Lesestufen, Lerngruppe, Herkunft, Piktogramme, Quellen der Texte, geprüfte Fassung, Inhalte laden und QR-Adresse liegen im eingeklappten Bereich „Für die Entwicklung“.

**14.11.2026:** Zweites Programm „Mama Muh in der Bücherei“ (Stadtbücherei Düsseldorf), Lerngruppe 4714; `materialien/4714.json` ist die unveränderte Ausgabe von Lauf 11b (Claude Sonnet 5.5, Prompt v0.9). Website v4_24: Stöber-Satz und Zusatzfrage ⭐⭐⭐ fest in der Website, größere Sterne, `lesetipps_vor_ort`/`rahmen.lesetipps` entfallen. Prompt v0.10 verworfen (Lauf 12), v0.11 aktuell (ungetestet).

**29.11.2026:** 4714 mit v4_24 geprüft (Ergebnis siehe Prüfregeln). 4714 ist das Material der Expertenbewertung (RQ3). Piktogramm-Dateien 2450, 2688, 7116 ergänzt. Nach dem Test am Gerät Website v4_25: Anrede „Liebe“, Phase 2 am Whiteboard auf zwei Seiten, Tablet-Seite „Eure Lesefutter-Karte“ mit Stöber-Satz nach dem Sachtext, gekürzte Interview-Einleitung, Abschlusstext ohne „findet ihr“, Schlussseite nach „Fertig“, „Große Schrift“ als erster Knopf, neue Frage zu den Vermutungen. Material 4714 unverändert.

**30.11.2026:** Prompt v0.12 mit Stilregeln für den Sachtext in Lauf 13 getestet (Rohfassung `materialien/archiv/4714_lauf13_sonnet_v0.12_roh.json`), nicht übernommen (Testbefund 21). Danach Programmprofil Schema 0.5 mit `besonderes` und `erlebnisse` (System Prompt 1 v0.4), System Prompt 2 v0.13 auf Basis von v0.11; Lauf 14, dann Präsentation im Profil gestrichen, Lauf 15. `materialien/4714.json` ist seitdem die unveränderte Ausgabe von Lauf 15 (Testbefund 22); Lauf 11b, 13, 14 und 15 liegen in `materialien/archiv/`.

**01.12.2026:** Website v4_26. Der QR-Code für die Tablets enthält immer die ID des geöffneten Materials, auch wenn im Browser eine Adresse ohne ID gespeichert ist (Fehler beim Gerätetest: Tablet zeigte „Noch kein Material“). „Große Schrift“ nur noch auf Seiten mit Fließtext; auf dem Handy (bis 760 px Breite) steht die Figur über dem Text, die Karten unter den Schritten, und die große Schrift ist kleiner (1,9 statt 2,4 rem), sodass nichts mehr über den Rand läuft. Material 4714 unverändert.

**02.12.2026:** Nach dem Gerätetest (⭐ zu schwer, obwohl die Kennwerte erfüllt sind) System Prompt 2 v0.14 mit Regeln E1–E5 für ⭐ (feste Zeitangaben, keine Rückverweise, keine trennbaren Verben mit Teil am Satzende, kurze bekannte Wörter, eine Aussage pro Satz); Lauf 16. `materialien/4714.json` ist seitdem die unveränderte Ausgabe von Lauf 16 (Testbefund 23); Lauf 15 bleibt in `materialien/archiv/`. Piktogramm-Datei 24829 lag bereits vor. Website unverändert (v4_26).

**02.12.2026 (Website v4_27):** Die Lesefutter-Karten (`#suchkarte`) brachen auf schmalen Bildschirmen um (Handy: Themen ohne Beschriftung, Namenszeile über den Rand). Seitdem zeigt der Bildschirm das A4-Blatt immer im Druckformat und verkleinert es als Ganzes auf die verfügbare Breite; der Druck ist unverändert (geprüft mit PDF-Ausgabe, eine A4-Seite).

Korrekturen der Lehrkraft speichert die Lehrkraftansicht nur im Browser; das Whiteboard zeigt sie, die Tablets nicht. Damit die Tablets sie zeigen, lädt die Entwicklerin die geprüfte Fassung herunter (Bereich „Für die Entwicklung“; `meta.hinweis` vermerkt Datum und geänderte Felder) und ersetzt damit `materialien/<ID>.json`. In der Anwendung übernähme das die Plattform: Sie speichert die freigegebene Fassung zentral und liefert sie an alle Geräte aus.
