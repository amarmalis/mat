# System Prompt 2 v0.10: Änderungen gegenüber v0.9 und Begründung

Stand 14.11.2026. Der vollständige Prompt steht in `prompts/system_2_v0.10.md`; v0.9 bleibt unverändert (`prompts/system_2_v0.9.md`, Läufe 10 und 11).

## A – Stöberzeit im Sachtext

**Anlass:** Lauf 11b (Befund 17). Das Programmprofil „Mama Muh in der Bücherei“ nennt keine Tätigkeit mit Büchern: `ausleihe` ist `null`, und die Stöberzeit steht als gesetzte Voraussetzung der Anwendung nicht im Profil (Stufe 1 trägt sie nie ein). Die Leitlinie L1 (Lesebezug) war deshalb nur durch Erfinden erfüllbar; das Modell hielt sich an die Grundregel „nur Belegtes“ und verfehlte L1.

**Änderung:** Der Sachtext nennt in jeder Fassung mit einem Satz die Stöberzeit und die Lesefutter-Karte (sinngemäß „Beim Besuch habt ihr auch Zeit zum Stöbern. Mit eurer Lesefutter-Karte sucht ihr euch selbst ein Buch aus.“), im letzten Abschnitt bzw. vor der Schlussfrage. Ohne Zeitpunkt und ohne Aussage zur Ausleihe. Grundregel 1 nennt die Stöberzeit als einzige Ausnahme; sie braucht keine Quelle. Der Satz erfüllt L1. Selbstprüfung Frage 11 ergänzt.

**Begründung:** Die Stöberzeit ist Voraussetzung des Konzepts (ohne sie hat die Lesefutter-Karte keine Funktion). Der Satz verbindet den Sachtext mit dem Interview und der Karte und macht den Lesebezug unabhängig davon, was die Bibliothek im Profil beschreibt.

**Grenze:** Das Material verspricht damit Stöberzeit auch dort, wo die Bibliothek sie nur bedingt vorsieht (Quelle zu „Mama Muh“: „bei ausreichender Zeit“). Die Voraussetzung muss bei der Auswahl des Programms gesichert sein, nicht im Material.

## B – Zusatzfrage für ⭐⭐⭐ fest

**Anlass:** Entscheidung A. Marx, 14.11.2026: Die Zusatzfrage „Was liest du gern?“ ist immer dabei. Nach Lesetipps zu fragen kann in der Stöberzeit geschehen und braucht, anders als die Ausleihe, keine formale Voraussetzung (Ausweis).

**Änderung:** `programmprofil.lesetipps_vor_ort` und `rahmen.lesetipps` entfallen. Die Webseite zeigt Zusatzfrage und Kartenzeile „Das lese ich gern“, sobald die Lerngruppe ⭐⭐⭐ gewählt hat. Älteres Material mit `rahmen.lesetipps` bleibt gültig; das Feld wird ignoriert.

## C – Webseite (nicht Prompt)

Größere Sterne in der Auswahl der Lesestufe am Tablet.

## Nicht geändert

Befund 18 (Fachwörter des Profils bleiben in der ⭐-Fassung) führt zu keiner Prompt-Änderung; er bleibt Sache der Durchsicht.

## Ergebnis (Lauf 12, 14.11.2026) und Folge: v0.11

Änderung A hat sich nicht bewährt. In Lauf 12a und 12b stand der Stöber-Satz in jeder Fassung, aber das Modell kürzte dafür Orte und Ablauf, auch in ⭐⭐ und ⭐⭐⭐ (Testprotokoll, Befund 19). v0.10 wird deshalb nicht eingesetzt.

**v0.11** (`prompts/system_2_v0.11.md`): entspricht v0.9 ohne das Lesetipps-Feld (Änderung B bleibt). Der Stöber-Satz steht fest in der Website (`assets/interview/de.json`, `sachtext.stoebern`, drei Fassungen; `sachtext.stoebern_uebersetzt` je Sprache einmal). Der Prompt sagt dem Modell, dass es nichts zur Stöberzeit schreibt; L1 gilt nur, soweit das Profil etwas zu Büchern hergibt. Prüfregel 19 prüft L1 nicht mehr, weil der feste Satz den Lesebezug immer herstellt. v0.11 ist nicht eigens getestet; das Material 4713 und 4714 stammt aus v0.9 (Läufe 10b und 11b).

**Grenzen:** Die festen Übersetzungen des Stöber-Satzes (Ukrainisch, Urdu, Portugiesisch) stammen aus den Ausgaben von Lauf 12 und sind nicht muttersprachlich geprüft; im Urdu weicht die Anrede des festen Satzes („tum“) von der des Materials aus Lauf 11b („aap“) ab. In einer Regelanwendung würden feste Texte je Sprache einmal fachkundig übersetzt und geprüft.
