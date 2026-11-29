# mat – Prototyp zur Masterarbeit

Prototyp zur Masterarbeit „LLM-gestützte Generierung lesemotivierender Vorbereitungsmaterialien für Bibliotheksbesuche von Grundschulklassen: Konzeption und prototypische Erprobung“ (M.LIS., TH Köln).

Die Website zeigt Material, das ein Sprachmodell zur Vorbereitung eines Bibliotheksbesuchs erzeugt hat. Eingabe sind die Angaben der Bibliothek zum Programm und die Angaben der Lehrkraft zur Klasse. Die Lehrkraft prüft das Material vor der Stunde.

**Website:** https://amarmalis.github.io/mat/

## Aufruf

Die Seite braucht immer eine Material-ID. Ohne `?id=` zeigt sie „Noch kein Material“.

```
https://amarmalis.github.io/mat/index.html?id=<ID>#<Ansicht>
```

### Vorhandenes Material

| ID | Programm | Bibliothek | Klasse |
| --- | --- | --- | --- |
| 4713 | Bibliotheksdetetkive | Stadtbücherei Straubing | 2/3 | öffentlich zugängliche Programmbeschreibung
| 4714 | Mama Muh in der Bücherei | Stadtbücherei Düsseldorf | 4a |

### Ansichten

| Ansicht | Zweck | Adresse (Beispiel 4714) |
| --- | --- | --- |
| Lehrkraft | Ablauf der Stunde, Durchsicht und Korrektur, offene Fragen an die Bibliothek | [?id=4714#lehrkraft](https://amarmalis.github.io/mat/index.html?id=4714#lehrkraft) |
| Klasse | Whiteboard für Phase 1 und 3 (Fridos Brief, Vermutungen, Fragen, Antwortbrief) | [?id=4714#klasse](https://amarmalis.github.io/mat/index.html?id=4714#klasse) |
| Tablet | Phase 2 in Paaren: Sachtext in drei Lesestufen, Interview | [?id=4714#tablet](https://amarmalis.github.io/mat/index.html?id=4714#tablet) |
| Lesefutter-Karten | Druckvorlage, zwei Karten je A4-Blatt | [?id=4714#suchkarte](https://amarmalis.github.io/mat/index.html?id=4714#suchkarte) |

Zwischen den Ansichten wechselt man auch über die Reiter oben auf der Seite.

## Grenzen des Prototyps

- Das Material wurde von Hand über eine Chat-Oberfläche erzeugt und hier abgelegt; die Website ruft kein Sprachmodell auf.
- Korrekturen in der Lehrkraftansicht gelten nur im selben Browser (Whiteboard), nicht auf den Tablets.
- Das Interview am Tablet gibt es nur auf Deutsch; übersetzt ist nur der Sachtext (maschinell, nicht geprüft).
- Einige Wortbilder haben noch kein Piktogramm und werden am Tablet nicht angezeigt.
- Das Foto der Bibliothek ist ein Platzhalter und zeigt nicht die genannte Bibliothek.

## Ordner

| Ordner | Inhalt |
| --- | --- |
| `materialien/` | erzeugtes Material je Lerngruppe (`<ID>.json`, Schema 0.8) |
| `lerngruppen/` | Angaben der Lehrkraft je Lerngruppe |
| `programme/` | Programmprofile der Bibliotheken |
| `prompts/` | System Prompts |
| `assets/` | Piktogramme, Interview-Texte, Schrift, Grafiken |
| `bilder/` | Fotos |
| `werkzeuge/` | Prüf- und Messskripte |
| `docs/` | Datenmodell |

## Lizenzen

Website: CC BY-NC-SA 4.0. Piktogramme: ARASAAC (Sergio Palao, Gobierno de Aragón), CC BY-NC-SA 4.0. Symbole: OpenMoji, CC BY-SA 4.0. Schrift: Andika, SIL Open Font License 1.1. QR-Code: qrcode.js, MIT. Foto: Libraries Team, CC BY 2.0. Die vollständigen Nachweise stehen in der Lehrkraftansicht.
