# Codesonne – Befunde aus der fachlichen und technischen Prüfung

Geprüft am 11.12.2026 anhand der [veröffentlichten Fassung](https://github.com/hinnerk-1/codesonne/blob/b78cfab7262e8bc09cfa8e7360be03274c57f569/index.html). **Stand 11.12.2026: alle fünf Befunde umgesetzt** (Claude). Die schrittweise Perlen-Animation zur Stoppkarte ist nicht gebaut; die Karte nutzt das Perlenbild im Text.

## 1. Beim Ablesen leuchten mehrere Zielfelder

**Nachstellen.** In der Grundeinstellung „Eigenschaften“ nacheinander die drei Basen von innen nach außen anklicken. Den dritten Basenring und den Ergebnisring getrennt betrachten. Für die nächste Folge wieder innen beginnen.

| Auswahl | Beobachtung im äußeren Ergebnisring |
| --- | --- |
| UAA | Das gemeinsame Feld für UAA und UAG sowie das getrennte Feld für UGA leuchten. |
| UAG | Beide Stoppfelder leuchten. |
| UGA | Beide Stoppfelder leuchten. |
| UUA | Beide Leucinfelder leuchten. |
| AUG und GCU als Gegenprobe | Jeweils ein Zielfeld leuchtet. |

Der gewählte Basenweg ist korrekt. In [male()](https://github.com/hinnerk-1/codesonne/blob/b78cfab7262e8bc09cfa8e7360be03274c57f569/index.html#L244) vergleicht die Darstellung des äußeren Rings das Ergebnis aller Abschnitte mit dem Ergebnis des Codons. Dadurch leuchten auch räumlich getrennte Abschnitte mit demselben Ergebnis.

**Ziel für die Korrektur.** Beim Lesen von innen nach außen nur den Abschnitt hervorheben, in dessen Indexbereich das gewählte Codon liegt. UAA und UAG teilen sich ein Zielfeld. Der dritte Basenring zeigt, welches von beiden gewählt wurde. Beim direkten Antippen eines äußeren Felds dagegen weiterhin alle zugehörigen Codons zeigen. Diesen Unterschied auch beim Auswählen eines Codons im Übersetzer prüfen.

## 2. Startsignal und Methionin unterscheiden

Die Legende nennt „Start (AUG, Methionin)“, das Ergebnisfeld nennt Methionin und die Zusatzinfo sagt „Startet jede Proteinkette“. Die automatische Suche nach dem ersten AUG ist eine vereinfachte Modellregel. Innerhalb einer laufenden Übersetzung steht AUG ebenfalls für Methionin.

**Textvorschlag für AUG.** „AUG steht für Methionin. Am Anfang kann es das Startsignal sein. Taucht AUG später noch einmal auf, wird ein weiteres Methionin eingebaut.“

**Textvorschlag für UAA, UAG und UGA.** „Stopp! Hier endet die Kette. Es kommt keine weitere Aminosäure dazu.“

Die Begriffe in Legende, Ergebnisfeld, Lernweg und Übersetzer aufeinander abstimmen. Mit der Folge `AUG GCU AUG UGA` prüfen, ob der Übersetzer nur am Anfang einen Start markiert, beide Methionine anzeigt und bei UGA endet. [Fachquelle zur Doppelfunktion von AUG](https://pmc.ncbi.nlm.nih.gov/articles/PMC3311535/)

## 3. Einstieg präzisieren

Die Formulierung „die Aminosäure, die es bedeutet“ ist sprachlich unklar und lässt die Stoppsignale aus.

**Textvorschlag.** „Lies ein mRNA-Codon von innen nach außen. Finde heraus, für welche Aminosäure es codiert oder ob es ein Stoppsignal ist.“

## 4. Die zehn Stolpersteine verständlicher machen

Die Antworten setzen teilweise Fachbegriffe voraus, die Lernende erst aufbauen. Das ist eine Einschätzung aus der Textprüfung. Ein Verständnistest mit einer Lerngruppe steht aus.

Erst eine Beobachtung oder ein Beispiel zeigen, dann in kurzen Sätzen erklären und anschließend den Fachbegriff nennen. Für die Überarbeitung eignen sich folgende Beispiele.

| Begriff | Erklärung für Lernende |
| --- | --- |
| komplementär | Die Basen passen paarweise zusammen. Beim Abschreiben der DNA passt zum Beispiel zu A ein U in der mRNA. |
| redundant | Verschiedene Codons können für dieselbe Aminosäure stehen. Probiere CUU und CUC aus. Beide stehen für Leucin. |
| Freisetzungsfaktor | Am Stoppsignal hilft ein Eiweiß dabei, die fertige Kette abzulösen. |
| Rasterschub | Fehlt ein Buchstabe, verschieben sich ab dieser Stelle die Dreiergruppen. |
| stumme Mutation | Ein Buchstabe ändert sich. Die Aminosäure bleibt gleich. |

**Beispiel für die Stoppkarte.** „Stell dir vor, du fädelst Perlen auf eine Schnur. Jede Perle steht für eine Aminosäure. Beim Stoppsignal hörst du auf. Die letzte Perle hast du schon vorher aufgefädelt.“ Eine schrittweise Animation könnte die Kette bis zum letzten Baustein verlängern, das Stoppsignal daneben anzeigen und die fertige Kette ablösen.

## 5. Fachlicher Fehler bei den DNA-Strängen

**Vorrangig korrigieren.** Im Übersetzer und in der vierten Stolpersteinkarte werden Matrizenstrang und codogener Strang als zwei verschiedene Stränge bezeichnet. Beide Begriffe bezeichnen denselben Strang. Die Auswahl, die nur T durch U ersetzt, muss „codierender Strang“ heißen. Auch die Beschriftung der Abbildung und den Übergabe-Prompt in AUFTRAG.md angleichen.

| Bezeichnung | Beispiel mit Leserichtung |
| --- | --- |
| Codierender DNA-Strang | 5′–ATG–3′ |
| Matrizenstrang (codogener Strang) | 3′–TAC–5′ |
| mRNA | 5′–AUG–3′ |

**Prüfkriterium.** Bei den angegebenen Richtungen müssen beide DNA-Eingaben zur selben mRNA führen. Die erwartete Richtung direkt an der Eingabe nennen. [Thieme – Transkription](https://www.thieme.de/de/transkription-11151.htm) · [Universität Mainz – Transkription und Genanordnung](https://molgen.biologie.uni-mainz.de/Downloads/PDFs/Grundpraktikum/Genexpression-EU-201819.pdf#page=13)
