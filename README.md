# Biologie-Werkzeuge für den Unterricht

Interaktive Seiten für den Biologie-Unterricht mit den Schwerpunkten Genetik,
Genomik und Biochemie: Erbgänge und Stammbäume, von der DNA zum Protein,
Sequenzen vergleichen, Enzyme und Proteine. Jede Seite ist eine einzelne,
selbstständige HTML-Datei auf GitHub Pages — keine externen Anfragen (eine Ausnahme: die Strukturvorhersage auf `gen-transkription.html`, nur nach ausdrücklicher Zustimmung), auch
Schriften und Daten (Sequenzen, Strukturen) sind eingebettet.

Online: https://cells.biodatum.io · Schwesterprojekt für die Chemie:
[atoms](https://github.com/SergioVargasRamirez/atoms) (https://atoms.biodatum.io)

| Datei | Inhalt | Entstehung |
|---|---|---|
| `index.html` | Startseite mit Karten zu den Werkzeugen, nach Themen gruppiert | von Hand |
| `dna-rna.html` | DNA und RNA: dNTP/NTP in Zeichnung und 3D, Unterschiede finden (weitere Teile folgen, siehe `OFFENE_PUNKTE.txt`) | von Hand, Daten aus `scripts/nukleotide` |
| `basenpaarung.html` | DNA-Synthese: neuen Strang aus dNTPs bauen (Richtung 5'→3', Pyrophosphat), Wasserstoffbrücken entdecken, 3D | Gerüst von Hand, Übung in `template/site/paarung.js` |
| `doppelhelix.html` | Doppelhelix in 3D: beliebige Sequenz eingeben (Text, Datei, Bausteine ziehen), DNA als Doppelhelix oder RNA als Einzelstrang | von Hand, Modul `template/site/helix3d.js` |
| `code-experiment.html` | Der Code im Reagenzglas: künstliche mRNAs übersetzen, Codons den Aminosäuren zuordnen (8 Aminosäuren, 26 Codons) | von Hand, Daten und Test in `template/site/code.js`, `scripts/code` |
| `codon-generator.html` | Codon-Generator: Walzen für die drei Basen, Aminosäure anzeigen, Tabelle des Standardcodes füllen | von Hand |
| `peptidbindung.html` | Die Peptidbindung: Kondensationsreaktion in 2D, Peptidebene in 3D, Drehversuch (ω, φ, ψ), Resonanz, Kette aus starren Ebenen | von Hand, Geometrie aus `template/site/peptid.js`, Test `scripts/protein` |
| `chargaff.html` | Chargaff-Experiment: simulierte DNA-Proben hydrolysieren, zählen, Streudiagramme, Aussagen prüfen | von Hand |
| `schmelztemperatur.html` | Schmelztemperatur: 30-bp-DNA erhitzen, Schmelzkurve (Nächste-Nachbarn-Modell), Tm gegen GC-Anteil | von Hand |
| `sekundaerstruktur.html` | Helix und Faltblatt: α-Helix, antiparalleles und paralleles β-Faltblatt aus Idealgeometrie in 3D, H-Brücken, Seitenketten, Perlen/Atome/Cartoon | von Hand (`peptid.js`, `cartoon.js`) |
| `rna-prozessierung.html` | Vom Transkript zur mRNA: Kappe, Spleißen (GU–AG), 3'-Spaltung nach AAUAAA, Poly(A)-Schwanz; Prüfung über das entstehende Protein (MSPLICED) | von Hand |
| `chromatin.html` | DNA-Verpackung und Zugänglichkeit: Verpackungsleiter, Nucleosom in 3D (1KX5, umschaltbar auf vier Nucleosomen 1ZBB), Zickzack-Faser (1ZBB), Chromatin umbauen mit Zeitraffer; Expertenmodus mit Histonmodifikationen und Transkriptionsfaktor | von Hand, Daten aus `scripts/chromatin/export_nucleosom.py` und `export_tetranucleosom.py` |
| `mitose.html` | Zellteilung bei Pflanzen- und Tierzellen (Schalter oben): Klasse 5 (Zellwecker oben links für die angeklickte Zelle; Zellen wachsen, Kern teilt sich, bei Pflanzen wächst in der Mitte eine Zellwand, bei Tieren schnürt sich die Zelle durch, Tochterzellen wachsen bis zur Schwellengröße), Klasse 9 (Cartoon der Phasen Inter-, Pro-, Meta-, Ana-, Telophase mit Zellplatte, Aufgabe „Welche Phase?“), Klasse 12 (Zellzyklus-Wecker oben links im Cartoon in allen Phasen; zusätzlich Prometaphase, G1/S/G2, Zellzyklus-Ring, DNA-Gehalt, Chromatiden, Kinetochore) | von Hand, Modell in `template/site/mitose.js`, Test `scripts/mitose` |
| `rna-typen.html` | mRNA, tRNA, rRNA: Kleeblatt und 3D der Hefe-tRNA-Phe (1EHZ), Anticodon und Wackelpaarung (mit Aufgabe), Ribosom-Schema | von Hand, Daten aus `scripts/rna/export_trna.py` |
| `proteinstruktur.html` | Von der Sequenz zur Faltung: Ubiquitin (1UBQ) in 3D, Primär-, Sekundär- und Tertiärstruktur, Cartoon, Faltung, hydrophober Kern | von Hand, Daten aus `scripts/protein/export_ubq.py` |
| `replikation.html` | Replikation: Gabel von links nach rechts mit Helikase, Primase und DNA-Polymerase III (Leitstrang in einem Stück, Folgestrang in Okazaki-Fragmenten von 8, 10 oder 20 Basen), danach Primer ersetzen (Polymerase I) und Nicks schließen (Ligase; jeweils anklickbar, der nächste Schritt pulsiert); Sequenz zufällig, Randstücke der Nachbargabeln. Eigener Teil Topoisomerase: Windungen stauen sich vor der Gabel zu einer Superspirale (mit/ohne Topoisomerase), 3D-Modell der Topoisomerase I mit DNA (PDB 1A36) und berechneter superspiralisierter DNA-Ring (0–6 Überkreuzungen, positiv/negativ) | von Hand, Plan in `template/site/replik.js`, Test `scripts/replikation`; Topoisomerase-Daten `template/site/topo-data.js` aus `scripts/replikation/export_topo.py` |
| `pcr.html` | PCR, Ansicht „Moleküle“: drei Zyklen (Denaturierung, Primeranlagerung, Elongation durch die Taq-Polymerase) an erfundener Sequenz mit Randstücken und farbig hinterlegter Zielsequenz; Strangtypen sichtbar, Zählwerk bis 40 Zyklen (2^n, 2^n − 2n mit reiner Zielsequenz) mit Diagramm; Auswahl der Polymerase (Taq oder normale), Expertenmodus für die Anlagerungstemperatur (Faustformel für die Tm der Primer: zu heiß, passend, zu kalt). Ansicht „Im Thermocycler“: ganzer Lauf mit einstellbarem Programm, Gerät, animierter Blick ins Röhrchen (Stränge trennen sich, Primer lagern sich an, Polymerase verlängert; Ausschnitt halbiert sich, wenn er zu voll wird), Temperaturkurve, Kopienzahl pro Zyklus (log/linear, Plateau, Nebenprodukte, Alterung der Taq) und Auswertung des Programms | von Hand, Modell in `template/site/pcr.js`, Test `scripts/pcr` |
| `methylierung.html` | DNA-Methylierung (Klasse 11/12): 14 CpG-Stellen eines erfundenen Promotors und Genkörpers anklicken; DNA als farbige Basenkästchen wie in `gen-transkription.html`; Wirkung auf Transkriptionsfaktor (Bindestelle), MBD-Proteine (kooperativ), Chromatin und Ablesung (RNA-Polymerase II startet je nach Zugänglichkeit, öffnet die Blase, baut RNA-Kästchen 5'→3' auf und löst sich; Schritte Initiation, Elongation, Termination, Tempo-Regler); Aufgaben mit Häkchen; danach Zellteilung mit hemimethylierten Strängen, DNMT1 aktiv oder gehemmt (Expertenmodus: Wirksamkeit), Tochterzelle zum Weiterverfolgen anklicken | von Hand, Modell in `template/site/methyl.js`, Test `scripts/methylierung` |
| `blutbildung.html` | Blutbildung: eine Vorläuferzelle wird zu Erythrozyt, Megakaryozyt, Monozyt oder Granulozyt; Transkriptionsfaktoren dauerhaft an oder aus schalten (Überexpression, Knock-out), Zelle zeichnet sich entsprechend, fertige Zellen lassen sich umprogrammieren; Häufigkeiten aus 300 Läufen, Logbuch; Expertenmodus mit dem Netzwerk aus elf Faktoren (Krumsiek et al. 2011), Regeltabelle zum Aufklappen | von Hand, Modell in `template/site/blutbildung.js`, Test `scripts/blutbildung` |
| `blutbaum.html` | Blutbildung als zeitlicher Stammbaum: Festlegungspunkte der Vorläuferzelle, auslösende Transkriptionsfaktoren an den Ästen, Anteil der Zellen als Astdicke, Zeit abspielen; Knock-out und Überexpression verändern den Baum (nicht erreichbare Äste gestrichelt); gleiches Modell wie `blutbildung.html`, Baum aus 1500 Läufen berechnet | von Hand, Modell in `template/site/blutbildung.js`, Test `scripts/blutbildung` |
| `gen-transkription.html` | Gen und Transkription: zufälliges Gen (Promotor mit TATA-Box, 2 bis 4 nummerierte Exons und Introns unterschiedlicher Länge, Terminator) in die richtige Reihenfolge bringen; danach laufen Transkription, 5'-Kappe, Spleißen, Poly(A) und Translation (jeweils anklickbar, der nächste Schritt pulsiert) ab; das Peptid (Chignolin oder Trpzip2, mindestens 10 Aminosäuren) lässt sich nach ausdrücklicher Zustimmung per ESMFold-Schnittstelle vorhersagen und als Cartoon oder mit Kugeln und Stäben in 3D ansehen (Schalter für Seitenketten und Sicherheit pLDDT) | von Hand, Regeln in `template/site/gen.js` (braucht `code.js`), Test `scripts/transkription` |
| `transkription.html` | Transkription: RNA an einer DNA-Vorlage aufbauen (NTPs, Hybrid-Helix in 3D) | wie `basenpaarung.html` |
| `abwehr_zeitraffer.html` | Abwehr im Zeitraffer: Zoomtafel von Sekunden bis Jahrzehnten, von Barrieren und Allergie bis zu Gedächtniszellen und Herdenschutz. | von Hand |
| `immunantwort_simulator.html` | Primäre und sekundäre Immunantwort: Antigenkontakt, Impfung und passive Immunisierung als Antikörperverlauf mit Gedächtniszellen. | von Hand |
| `allergie_mastzelle.html` | Allergie in sieben Schritten an der Mastzelle: Sensibilisierung, Histamin, Symptome; Medikamente der richtigen Stelle zuordnen. | von Hand |
| `hiv_vermehrung_therapie.html` | HIV: Vermehrungszyklus in der T-Helferzelle, Angriffspunkte der Wirkstoffe aus Befunden bestimmen, schematischer Verlauf mit und ohne Therapie. | von Hand |
| `bakterienwachstum.html` | Bakterienwachstum: Anlauf-, exponentielle, stationäre und Absterbephase; Generationszeit, Temperatur, Nährstoffe; Antibiotikum und Resistenz. | von Hand |
| `wettlauf_erreger_abwehr.html` | Wettlauf Erreger gegen Abwehr: Erstinfektion, Zweitinfektion mit Gedächtniszellen und fehlende T-Helferzellen im Vergleich, mit einstellbarer Teilungszeit der Erreger. | von Hand |
| `herdenimmunitaet_rzahl.html` | R-Zahl und Herdenimmunität: Ausbreitung in 1600 Personen simulieren, Impfquote und Wirksamkeit verändern, Schwelle ablesen. | von Hand |
| `impfstatus_covid.html` | Covid-19 nach Alter und Impfstatus: Todesfälle und Fälle pro 100 000 und Woche, absolute Zahlen und Verhältnis (CDC-Daten, 2021–2022). | von Hand |
| `quellen.html` | Quellen und Danksagung, Mitmachen (`#mitmachen`) | von Hand |
| `impressum.html` | Impressum, Haftungsausschluss, Lizenz, Einbetten | von Hand |
| `datenschutz.html` | Datenschutz (keine Cookies, kein Tracking, keine genetischen Daten, Hosting GitHub Pages) | von Hand |

## Gemeinsame Teile: `template/site/` und `build.py`

Was auf allen Seiten gleich ist, steht **an einer Stelle** und wird von
`python3 build.py` in jede Seite kopiert, damit jede Seite eine einzelne,
selbstständige Datei bleibt:

| Quelle | Ziel in jeder Seite |
|---|---|
| `template/site/nav.html` | Kopfleiste (Menü-Knopf, „Alle Seiten“, Hell/Dunkel-Knopf) und Seitenmenü (am Rand eingeklappt, Zustand wird gemerkt; Darstellung System/Tag/Nacht), direkt nach `<body>` zwischen `<!--SITENAV-->` und `<!--/SITENAV-->`; die eigene Seite bekommt `aria-current="page"` (Aufbau wie in atoms) |
| `template/site/keywords.json` | Stichwörter je Seite (von Hand pflegen): grauer Block „Stichwörter“ nach `</main>` auf jeder Seite, Suchbegriffe `data-k` an den Karten der Startseite; ein Klick auf ein Stichwort sucht auf der Startseite |
| `template/site/nav.css` | `<style id="sitenav-css">` vor `</head>` |
| `template/site/palette.js`, `nuc-data.js`, `helix.js`, `mol3d.js`, `dna2d.js` | Farbtabelle, Nukleotid-Daten, Helix-Bau, 3D-Ansicht, Strukturformeln: zwischen `/*__MARKE__*/` in `dna-rna.html` und `basenpaarung.html` |
| `template/site/font.css` | `<style id="font-css">` vor `</head>`: Source Sans 3 als woff2, normal und kursiv |

Diese Blöcke in den Seiten nicht von Hand bearbeiten, sie werden beim
nächsten Build überschrieben. Neue Seiten schreibt man ohne sie; `build.py`
fügt sie ein.

**Gemeinsame Skripte und Daten:** Brauchen mehrere Seiten denselben Code
(zum Beispiel eine DNA-Zeichnung oder eine Sequenztabelle), kommt er nach
`template/site/` und in die Liste `SNIPPETS` in `build.py`. Die Seiten
markieren die Stelle mit `/*__MARKE__*/` und `/*__/MARKE__*/`; `build.py`
setzt dazwischen den aktuellen Inhalt der Quelldatei ein. Änderungen also in
`template/site/` machen, nicht in den Seiten.

## Neue Seite

1. `seite.html` anlegen: `<!DOCTYPE html>`, `lang="de"`, `<title>`,
   `<meta name="description">`, eigene Farben als Variablen auf `:root` mit
   hellem und dunklem Schema (Vorlage: `index.html` oder `impressum.html`).
   Ohne Menü und Schrift.
2. Eintrag in der passenden Themengruppe von `template/site/nav.html`
   ergänzen (neue Gruppe mit `<p class="sidenav-group">…</p>` über
   „Über die Seiten“).
3. In `index.html` die Karte der Seite verlinken (`<a class="card" href="…">`
   statt `<div class="card soon">`) bzw. eine neue Karte ergänzen. Das Thema
   der Karte ist die Überschrift davor; Suche und Themenfilter laufen ohne
   weitere Einträge.
3a. Stichwörter der Seite in `template/site/keywords.json` eintragen (nur
   Begriffe, die auf der Seite vorkommen); `build.py` bricht ab, wenn eine
   Karte keinen Eintrag hat.
4. Quellen der Daten und Modelle in `quellen.html` eintragen: Datenbank,
   Kennung des Eintrags, Abrufdatum, Lizenz der Quelle.
5. Zeile in der Tabelle oben ergänzen.
6. `python3 build.py` ausführen.

Jede Seite mit einer Simulation hat einen Abschnitt „Modell und Grenzen“:
Was zeigt das Modell, wo weicht es von der Wirklichkeit ab? Der
Haftungsausschluss im Impressum verweist darauf.

## Validierung durch `build.py`

Bevor etwas geschrieben wird, prüft `build.py`:

- jeder Link im Menü zeigt auf eine vorhandene Seite,
- jede Seite (außer `index.html`) steht im Menü.

Jeder Fehler nennt die betroffene Datei; dann wird keine Seite verändert.
Außerdem bricht `build.py` ab, wenn einer Seite `</head>` oder `<body>`
fehlt oder eine Marke `/*__MARKE__*/` keine Endmarke hat. Ein zweiter Lauf
ohne Änderungen schreibt nichts.

## Workflow

1. Seite oder `template/site/` bearbeiten.
2. `python3 build.py` ausführen.
3. Seite im Browser öffnen und prüfen (hell und dunkel, schmales Fenster).
4. Änderungen committen und pushen (Quelle unter `template/` und die
   aktualisierten Seiten gehören zusammen in einen Commit).

Ein GitHub-Action-Workflow (`.github/workflows/build.yml`) führt `build.py`
bei jedem Push auf `main`, der Seiten, `template/` oder `build.py` ändert,
zusätzlich aus und committet die aktualisierten Seiten, falls man das selbst
vergisst — der lokale Lauf vorher bleibt aber der schnellere Weg, um Fehler
sofort zu sehen.

## Rechenskripte

`scripts/` ist für Skripte gedacht, die Daten für die Seiten erzeugen
(zum Beispiel Sequenzen oder Strukturen aus öffentlichen Datenbanken holen
und verkleinern). Sie gehören nicht zu den Seiten; Ergebnisse landen in
`results/` und werden nicht eingecheckt. Details in `scripts/README.md`.

## Schrift

Alle Seiten nutzen Source Sans 3 (SIL Open Font License), als variable
woff2-Schrift (normal und kursiv) aus `template/site/font.css` direkt im
`<style>` eingebettet.

## Ordnerstruktur

```
.github/
  FUNDING.yml         — „Sponsor“-Knopf auf GitHub (Buy Me a Coffee)
  workflows/build.yml — führt build.py bei jedem Push aus
template/site/
  nav.html            — Seitenmenü (Einträge nach Themen gruppiert, Schutz vor Einbetten)
  nav.css             — Aussehen des Menüs
  font.css            — eingebettete Schrift
scripts/              — Skripte, die Daten für die Seiten erzeugen (nukleotide/: Nukleotid- und Helixdaten, Test mit node)
build.py              — kopiert Menü, Schrift und gemeinsame Skripte in jede Seite
CNAME                 — Domain für GitHub Pages (cells.biodatum.io)
*.html                — die Seiten, werden von GitHub Pages ausgeliefert
```

## Offen / nächste Schritte

- Die Karten auf der Startseite (Erbgänge, Stammbäume, Von der DNA zum
  Protein, Sequenzen vergleichen, Enzyme bei der Arbeit, Proteine falten)
  sind Vorschläge und als „In Vorbereitung“ markiert; noch keine davon ist
  umgesetzt.
- Jahrgangsstufen (`<span class="tag">`) und Lehrplanbezug ergänzen, sobald
  die Seiten feststehen.
- GitHub Pages für das Repository einschalten und den DNS-Eintrag für
  `cells.biodatum.io` setzen.

## Lizenz

© 2026 Dr. Sergio Vargas, biodatum.io. Seiten, Texte, Abbildungen, Quellcode
und Daten stehen unter [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de)
(Namensnennung – Nicht kommerziell – Weitergabe unter gleichen Bedingungen),
vollständiger Text in `LICENSE`. Zur Namensnennung gehört verbindlich der
Verweis auf https://cells.biodatum.io: „Biologie-Werkzeuge für den Unterricht“,
Dr. Sergio Vargas, biodatum.io, https://cells.biodatum.io, CC BY-NC-SA 4.0.
Kommerzielle Nutzung nur mit gesonderter Lizenz: info@biodatum.io.
Ausgenommen sind die eingebettete Schrift Source Sans 3 (SIL Open Font
License 1.1) und Daten aus öffentlichen Datenbanken, die die Bedingungen
ihrer Quelle behalten (siehe `quellen.html`). Die Inhalte werden ohne Gewähr
bereitgestellt; siehe `impressum.html` (Haftungsausschluss) und
`datenschutz.html`.

## Mitmachen

Fehler und Wünsche bitte als Issue melden:
https://github.com/SergioVargasRamirez/cells/issues. Fachliche Fehler am
besten mit Quelle (Kennung des Datenbankeintrags oder Fachartikel).
Verbesserungen gern als Pull Request. Ohne GitHub-Konto: info@biodatum.io.

Wer das Projekt unterstützen möchte:
[Kaffee spendieren](https://buymeacoffee.com/sergiovargasramirez).

Die Seiten dürfen nicht in andere Webseiten eingebettet werden. GitHub Pages
kann keine HTTP-Header wie `X-Frame-Options` setzen; deshalb blendet ein
Skript im Seitenmenü (`template/site/nav.html`) die Seite in fremden Rahmen
aus und zeigt nur einen Link.
