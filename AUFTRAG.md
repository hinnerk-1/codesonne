# Übergabe-Prompt: Codesonne für Biologie

Diesen Text als ersten Auftrag an Claude Code oder Codex geben (z. B. nach `/clear` oder bei Token-Limit). Erst lesen, dann `git pull`, dann am Stand im Repo weiterarbeiten.

## Ziel
Eine interaktive Lernseite **„Codesonne“** für den Biologieunterricht (Sek I/II, Proteinbiosynthese): Schülerinnen und Schüler lesen mRNA-Codons von innen nach außen ab und finden die Aminosäure. Zielgruppe sind **Lernende**, nicht Lehrkräfte (keine Didaktik- oder Quellen-Abschnitte für Lehrkräfte; nur eine knappe Zeile zur Datenherkunft).

## Inhalt
1. **Die Codesonne** – bildschirmfüllend in der Mitte, Mittelpunkt der Seite.
   - Innen 5′-Base, dann 2. Base, dann 3. Base, außen die Aminosäure (Dreibuchstaben- und Einbuchstabencode, deutscher Name).
   - Standardcode (mRNA, Basen A, U, G, C). Startcodon AUG (Methionin), Stoppcodons UAA, UAG, UGA.
   - Antippen einer Base nach der anderen (innen → außen) zeigt den Leseweg; Ergebnis groß mit Erklärung.
   - Eingabe/Übersetzer: mRNA-Sequenz eingeben (oder DNA eingeben: Matrizenstrang = codogener Strang 3′→5′, codierender Strang 5′→3′; beide führen zur selben mRNA), Codon für Codon übersetzen, Leseweg in der Sonne animiert.
   - Hervorheben: Aminosäure-Gruppen (unpolar, polar, sauer, basisch), Start/Stopp, Synonyme Codons (Redundanz).
2. **Stolpersteine** (typische Fehler beim Lernen, je mit Erklärbild, erst selbst entscheiden, dann aufdecken), z. B.: Codesonne gilt für mRNA, nicht DNA (U statt T); Leserichtung 5′→3′ und innen→außen; Matrizenstrang (= codogener Strang) vs. codierender Strang; Codon ≠ Anticodon; Code ist redundant (mehrere Codons, eine Aminosäure), aber eindeutig; Stoppcodon codiert keine Aminosäure; Leseraster/Verschiebung; „ein Gen = ein Merkmal“ u. ä. Ergänzt um die Ergebnisse der Recherche (siehe RECHERCHE.md).
3. **Lernhilfen**: kurze Schrittfolge zum Ablesen, Merksätze, kleine Übungen mit sofortiger Rückmeldung (Codon → Aminosäure, Sequenz → Peptid, Mutation einsetzen: stumm / Missense / Nonsense / Rasterschub).

## Gestaltung (verbindlich – vollständige Fassung: `DESIGNREGELN.md` im Repo hinnerk-1/nw-lernseiten)
- **Nicht** das Design des Periodensystems kopieren (kein Paradoxia-Stil, keine Fraunces/Inter-Kombination, kein Lavendel-Navy-Verlauf).
- **Grünes Setting**, an der Grenze zum Fotorealismus, aber nicht ganz: weiche Licht- und Materialwirkung (z. B. Blattgrün, Licht durch Laub, feuchte, organische Oberflächen), Tiefenunschärfe, feine Körnung. **Einzelne Details leuchten** (gewählte Base, Leseweg, Start/Stopp) – sparsam.
- **Mittel zum Zweck:** Die Inhalte stehen immer im Vordergrund. Jede Grafik muss einen für Laien erkennbaren fachlichen Bezug haben; keine Effekte als Selbstzweck.
- **Ausrichtung & Kohärenz** (Prüfliste vor jeder Abgabe):
  1. Abstände nur aus 4/8/12/16/24/32/48 px; Spalten enden gemeinsam.
  2. Jede Kante auf einer Fluchtlinie mit etwas anderem; Knopfgruppen bündig.
  3. Bedienelemente einer Zeile gleich hoch (44 px), gemeinsame Mittellinie.
  4. Nichts liegt über dem Inhalt (Steuerung neben/unter der Sonne); Text nie auf unruhigem Grund ohne deckende Fläche.
  5. Navigation/Steuerung immer gleich platziert, gleich benannt, gleiche Funktion = gleiches Aussehen.
  6. Nähe gruppiert; zwischen Gruppen einheitlich größerer Abstand.
  7. Flattersatz mit Silbentrennung (`hyphens:auto`, `text-wrap:pretty`), kein Blocksatz.
  8. Prüfen in 390 px (Handy), iPad quer 1180×820 und hoch 820×1180 per Bildschirmfoto.
- Handy: Sonne füllt die Breite; Auswahl, die nicht passt, als Auswahlmenü statt abgeschnittener Leisten; kein Safari-Doppeltipp-Zoom (`touch-action: manipulation`); Doppel-Tipp-sichere Knöpfe.
- „Bewegung reduzieren“ respektieren. Barrierearm: Tastatur, Fokus sichtbar, Kontraste ≥ 4,5:1 für Text.

## Technik
- Statische Seite ohne Build: `index.html` (+ ggf. eigene `.js`/`.css`), Schriften von Google Fonts, Bibliotheken nur von cdnjs/jsdelivr.
- Repo: `hinnerk-1/codesonne` (öffentlich), GitHub Pages aus `main` /: https://hinnerk-1.github.io/codesonne/
- Push: `git push` (gh-Helfer ist im Repo eingetragen). Commits deutsch, kurz, mit „Co-Authored-By“-Zeile des Assistenten.
- Nach jedem Push: Bildschirmfotos (390, 1180×820) prüfen, dann melden, was geprüft wurde.

## Stand (11.12.2026)
Fertig und online: Sonne (Canvas, Antippen innen → außen, Leseweg leuchtet, außen tippen = alle Codons der Aminosäure), Ablesefeld mit Eigenschaft/essenziell/Synonymen/Alltagsnotiz, Hervorheben (Eigenschaften, Start & Stopp, essenziell), Lernweg in 5 Schritten, Übersetzer (mRNA / Matrizenstrang / codierender Strang, Umschalten rechnet dieselbe mRNA um, Leseraster, Mutation: stumm/Missense/Nonsense/Rasterschub), Übungen in beide Richtungen mit Punkten, 10 Stolpersteine mit Erklärbild. Befunde aus BEFUNDE.md (Codex) am 11.12.2026 umgesetzt: nur das Zielfeld des gewählten Codons leuchtet, AUG = Methionin/Startsignal, Stopp-Texte, Einstieg, Stolpersteine einfacher (Beispiel → Erklärung → Fachbegriff), codierender statt codogener Strang.

Ergänzt am 11.12.2026 (Claude): Stoppkarte als Ablauf (Perlen fädeln, Stopp bleibt leer, Kette löst sich; bei „Bewegung reduzieren“ mit Knopf „Weiter“). Zoom der Sonne (+/− unter der Sonne, zwei Finger, Strg/⌘ + Mausrad; Mausrad allein scrollt die Seite; Treffer auch gezoomt geprüft). Übungen: Aufgabe und Rückmeldung direkt unter der Sonne, Sperre gegen Doppelzählung, „Übung beenden“, kein Springen mehr bei jeder Runde, Stoppcodons als Frage „Wofür steht …?“. Übersetzer: „Keine Änderung“, „Stoppsignal bleibt“, „Start geht verloren“, Rasterschub mit Stopp bzw. „kein Stopp mehr“. Neu: Animation „Am Ribosom“ unter dem Übersetzer (mRNA, kleine/große Untereinheit mit E/P/A, tRNA mit Anticodon 3′→5′, wachsende Kette, Freisetzungsfaktor am Stopp), gekoppelt an Eingabe und Codon-Knöpfe, mit Abspielen/Pause, Schritt, Zeitleiste.

Offen / Ideen:
- Auf echtem iPhone/iPad: Zwei-Finger-Zoom und Verschieben der Sonne, Bildrate der Ribosom-Animation.
- Wobble (Mehrdeutigkeit der 3. Anticodon-Base) ist bewusst weggelassen.

Recherche-Ergebnisse in `RECHERCHE.md`. Zusammenhängende Projekte: `~/Projekte/Periodensystem` (Chemie), Prompts für weitere NW-Seiten im Repo `hinnerk-1/nw-lernseiten`.
- 12.12.2026: Automodus (Abspielknopf neben Zurücksetzen): 4 Schritte zu den Regeln der Sonne – U in der Mitte = unpolar, A in der Mitte = polar/geladen + 2 Stopps, dritte Base oft egal (stumme Mutation, Gegenbeispiel UAU→UAA), ein Start/drei Stopps. Schritt für Schritt per „Weiter“/„Beenden“ (Lesetempo bestimmen die Lernenden); Antippen der Sonne, Übung oder Übersetzer beendet ihn.
- 12.12.2026 (Prüfbericht-Nachbesserung auf `main`): Modusgetrennte T/U-Prüfung im Übersetzer mit Fachhinweis; Übungen ohne Lösungsverrat vor Abgabe (Ring 4 in „Aminosäure → Codon“ gesperrt, Ring 4 + Ablesefeld in „Codon → Aminosäure“ verdeckt); heller Text (`#eef6ea`) auf `#3c6a4a`-Sektoren (Kontrast ≥ 4,5:1); zweispaltiges Querformat-Layout ab 960 px Breite / ≤ 900 px Höhe für iPad quer (1180×820 ohne Scrollen); Tastaturfokus nach „Weiter“, Tour-Ende und Codon-Chip-Wahl; `.mini` auf 44×44 px und sauberes Grid; Ribosom-Leertext bei unklaren Zeichen, Stoppcodon am Anfang und iOS-Doppeltipp-Fänger mit Bewegungsprüfung.
