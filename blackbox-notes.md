# Joseph AI Blackbox Notes

## Ziel dieses Dokuments

Wir schärfen Joseph zunächst als Blackbox:

- Was gibt der Nutzer konkret ein?
- In welchem Ablauf gibt er diese Inputs ein?
- Welche Inputs sind in welchem Schritt Pflicht?

Der Fokus liegt zunächst nur auf dem Input-Workflow, noch nicht auf der internen technischen Verarbeitung.

## Bisherige gemeinsame Festlegung

### 1. Kein Freitext-Prompt als Haupteingabe

Joseph soll nicht primär über einen freien Prompt gesteuert werden.

Der Kerninput ist ein strukturiertes Eingabeformular mit festen Feldern.

Freitext kann optional als Zusatzhinweis existieren, ist aber nicht die Hauptlogik.

### 2. Schritt 1 ist ein Formular für Falldaten

Wenn ein Nutzer einen neuen GBU-Workflow startet, sieht er zuerst ein Formular mit fachlichen Pflichtfeldern.

Beispiele für diese Felder:

- Arbeitsbereich
- Anlass
- Scope
- Tätigkeit
- betroffene Personengruppen

Optional können weitere strukturierte Angaben ergänzt werden.

### 3. Noch keine generische Nachweis-Pflicht im ersten Schritt

Wir wollen im ersten Schritt nicht pauschal verlangen:

- irgendein PDF
- irgendein Video
- irgendein Foto

Das wäre zu beliebig und fachlich zu unscharf.

### 4. Nachweise werden erst im zweiten Schritt gezielt angefordert

Nach dem Ausfüllen der Falldaten klickt der Nutzer auf `Weiter`.

Dann prüft das System, ob die Angaben ausreichen, um den GBU-Falltyp bzw. den konkreten Bedarf besser einzuordnen.

Auf Basis dieser Einordnung fordert Joseph im zweiten Schritt gezielt die passenden Nachweise an.

Beispiele:

- Video oder Fotos eines Bereichs
- Sicherheitsdatenblatt
- Maschinenunterlagen
- Prüfberichte
- Messberichte

### 5. Zweistufiger Input-Flow

Der bisher bevorzugte Ablauf ist:

1. Schritt 1: Falldaten strukturiert erfassen
2. System leitet daraus den wahrscheinlichen GBU-Typ bzw. Nachweisbedarf ab
3. Schritt 2: passende Nachweise gezielt anfordern

### 6. Produktlogische Begründung

Dieser Ablauf ist sauberer als ein generisches Upload-Feld, weil:

- der Nutzer klarer geführt wird
- die Anforderungen weniger willkürlich wirken
- pro Falltyp passendere Pflicht-Inputs gefordert werden können
- Joseph fachlich präziser steuern kann, welche Evidenz überhaupt gebraucht wird

## Aktueller Zwischenstand in einem Satz

Joseph startet einen neuen GBU-Workflow nicht mit einem freien Prompt oder einem beliebigen Upload, sondern zuerst mit strukturierten Falldaten und fordert erst danach, abhängig vom erkannten Falltyp, die passenden Nachweise gezielt an.

## Ergänzung: Was nach dem Nachweis-Upload passiert

### 7. Erster Verarbeitungsprozess nach dem Upload

Nachdem der Nutzer die im zweiten Schritt geforderten Nachweise hochgeladen hat, startet Joseph eine erste Analyse.

Diese Analyse liefert zunächst noch nicht direkt die finale GBU zurück.

### 8. Erstes Feedback des Systems

Das erste Analyseergebnis hat zwei Hauptteile:

- welche Informationen bereits erfolgreich und verwertbar erkannt wurden
- welche Informationen noch fehlen, unzureichend sind oder qualitativ nicht ausreichen

Beispiele für unzureichende Inputs:

- Videoqualität zu schlecht
- Inhalte nicht lesbar
- falsches Dokument hochgeladen
- relevantes Dokument fehlt
- Nachweis passt nicht zum Fall

### 9. Human-in-the-Loop-Zyklus

Nach dem ersten Feedback folgt ein iterativer Nachbesserungsprozess.

Der Nutzer kann:

- fehlende Informationen ergänzen
- bessere oder zusätzliche Nachweise hochladen
- auf Rückfragen antworten

Joseph analysiert danach erneut.

Dieser Zyklus wiederholt sich, bis die Datengrundlage ausreicht, um einen belastbaren GBU-Entwurf zu erzeugen.

Wichtig:

Joseph sollte nicht behaupten, dass nun garantiert alle relevanten Informationen vollständig vorliegen.

Stattdessen sollte Joseph signalisieren, dass die vorhandene Datengrundlage für einen belastbaren Entwurf ausreicht.

### 10. MVP-Kernworkflow

Der bisherige MVP-Kernworkflow ist damit:

1. Falldaten strukturiert erfassen
2. passende Nachweise gezielt anfordern
3. Nachweise analysieren
4. verwertbare Fakten und Lücken zurückmelden
5. Human-in-the-Loop-Nachbesserung
6. belastbaren GBU-Entwurf erzeugen
7. Entwurf prüfen, bearbeiten und freigeben

## Ergänzung: Form des Outputs für den Nutzer

### 11. Keine PDF als Arbeitsformat

PDF ist kein geeignetes Bearbeitungsformat für den Nutzer.

PDF sollte nur Endexport sein.

### 12. Keine reine freie Textausgabe als langfristige Lösung

Eine reine Textausgabe wäre für den MVP zwar einfacher, ist aber langfristig zu schwach und zu unstrukturiert.

Insbesondere bei Tabellen, Statuswerten, Bildern und formalen Dokumentteilen stößt reiner Text schnell an Grenzen.

### 13. Entscheidung: strukturierter Editor in der UI

Der belastbare Arbeitsmodus ist daher:

- interne Datenstruktur, z. B. JSON
- strukturierte Darstellung in der UI
- direkte Bearbeitung durch den Nutzer in der Oberfläche
- PDF erst als finaler Export

Das bedeutet:

Der Nutzer bearbeitet nicht primär eine Datei, sondern einen strukturierten Entwurf direkt in der Anwendung.

### 14. Ehrliche Abwägung

Es gibt im Kern zwei Wege:

1. einfache Text-/Dokumentansicht mit minimaler Bearbeitung
2. echter strukturierter Editor

Für ein belastbares Produktbild wurde festgehalten:

Der einfachere Textansatz ist zwar für einen sehr kleinen MVP denkbar, aber mittelfristig nicht ausreichend.

Deshalb ist die Richtung klar:

Joseph braucht perspektivisch einen echten strukturierten Review- und Bearbeitungsmodus in der UI.

## Ergänzung: Logik zur Bestimmung des GBU-Falltyps

### 15. Problemstellung

Nach Schritt 1 liegen zunächst nur die strukturierten Falldaten vor, aber noch nicht die gezielt angeforderten Nachweise.

Trotzdem muss das System aus diesen Angaben bereits ableiten:

- welcher GBU-Falltyp wahrscheinlich vorliegt
- welche Nachweise im nächsten Schritt angefordert werden sollen

### 16. Entscheidung: LLM-gestützte Einordnung mit Guardrails

Für diese Falltyp-Bestimmung wurde als bevorzugte Richtung festgehalten:

- LLM-gestützte Einordnung
- aber nicht als freie, unkontrollierte Textentscheidung
- sondern mit festen Strukturen, erlaubten Ausgabewerten und technischer Validierung

Die Grundidee ist:

`Pflichtfelder -> LLM klassifiziert Fall -> System validiert Ergebnis -> passende Nachweise werden angefordert`

### 17. Warum nicht nur freier Prompt

Ein einfacher System Prompt allein reicht dafür voraussichtlich nicht aus, weil die Ausgabe sonst:

- zu instabil
- zu frei
- schwer testbar
- schwer auditierbar

werden kann.

### 18. Zielbild für eine robuste LLM-Variante

Die LLM-gestützte Falltyp-Erkennung soll stabilisiert werden durch:

- feste Eingabestruktur
- feste Falltyp-Taxonomie
- strukturierte Ausgabe
- Schema-Validierung
- zusätzliche harte Regeln als Sicherheitsnetz

### 19. Feste Eingabestruktur

Das Modell soll keine unstrukturierte Beschreibung bekommen, sondern klar benannte Felder, zum Beispiel:

- Anlass
- Arbeitsbereich
- Tätigkeit
- Maschine
- Stoff
- Personengruppen
- Zusatzhinweise

### 20. Feste erlaubte Ausgaben

Das Modell darf Falltypen nicht frei erfinden, sondern nur aus einer festen, vordefinierten Liste auswählen.

Ebenso sollen auch angeforderte Nachweisarten aus einer festen Liste stammen.

### 21. Strukturierte Ausgabe

Das Modell soll nicht als Fließtext antworten, sondern in einer festen Struktur, z. B. mit:

- primärem Falltyp
- sekundären Falltypen oder Zusatzmodulen
- verpflichtenden Nachweisen
- empfohlenen Nachweisen
- Unsicherheiten
- kurzer Begründung

### 22. Validator und Fallback

Die LLM-Ausgabe muss technisch validiert werden.

Wenn die Antwort:

- ungültige Werte enthält
- Pflichtangaben nicht erfüllt
- nicht dem erwarteten Schema entspricht

dann wird sie verworfen, erneut angefragt oder an einen Fallback übergeben.

### 23. Harte Regeln als Sicherheitsnetz

Zusätzlich zur LLM-Einordnung soll es harte Regeln geben, die nicht verletzt werden dürfen.

Beispiele:

- wenn ein Gefahrstoff betroffen ist, darf ein Sicherheitsdatenblatt nicht einfach weggelassen werden
- wenn eine Maschine betroffen ist, muss ein passender Vor-Ort- oder Dokumentennachweis angefordert werden

Das bedeutet:

Das LLM darf flexibel einordnen, aber nicht sicherheitskritische Mindestlogik aushebeln.

### 24. Bevorzugte Architekturidee

Die aktuell bevorzugte Logik ist daher:

1. strukturierte Falldaten gehen an das Modell
2. das Modell klassifiziert den Fall innerhalb einer festen Taxonomie
3. die Ausgabe wird gegen Schema und Regeln validiert
4. daraus werden die Nachweisanforderungen für Schritt 2 erzeugt

Kurzform:

Nicht freies LLM-Raten, sondern LLM-gestützte Klassifikation mit strukturierten Outputs, Validator und Regel-Guardrails.

## Ergänzung: Verarbeitung nach Eingang der Nachweise

### 25. Falldaten bleiben auch nach Upload relevant

Die ursprünglich im Formular erfassten Falldaten werden durch die Nachweise nicht ersetzt.

Für die Verarbeitung nach Schritt 2 werden immer beide Seiten gemeinsam benötigt:

- strukturierte Falldaten aus dem Formular
- hochgeladene Nachweise

Die Nachweise allein reichen fachlich nicht aus, weil sie ohne Kontext oft nicht eindeutig interpretierbar sind.

### 26. Grobe Nachweisarten

Für die weitere Architekturbetrachtung reicht zunächst eine grobe Unterteilung der Nachweise in:

- Fotos
- Videos
- PDF-/Dokumentdateien
- Messwerte oder andere strukturierte Zahlenwerte
- manuelle Nutzerantworten

Die feinere Unterteilung einzelner PDF-Typen kann später erfolgen.

### 27. Ziel der Formatverarbeitung

Die Verarbeitungslogik der einzelnen Formate soll Inputs nicht bloß auf reinen Text reduzieren.

Stattdessen sollen aus jedem Input strukturierte, verwertbare Artefakte entstehen, insbesondere:

- extrahierte Inhalte
- erkannte Fakten
- Metadaten
- Qualitätsbewertung
- Unsicherheiten

Kurzform:

Nicht nur `Datei -> Text`, sondern `Datei -> strukturiertes Artefakt`.

### 28. Strukturierte Eingabeobjekte als JSON-Artefakte

Die gemeinsame Vorstellung ist:

- Formularinput wird zu einem JSON-Objekt
- Video wird zu einem strukturierten JSON-Artefakt
- PDF wird zu einem strukturierten JSON-Artefakt
- Foto wird zu einem strukturierten JSON-Artefakt
- weitere Input-Arten ebenfalls zu eigenen strukturierten Artefakten

Diese Artefakte sollen nicht lose nebeneinander stehen, sondern zu einem gemeinsamen Fallobjekt zusammengeführt werden.

### 29. Gemeinsames Case-Objekt

Für das weitere Reasoning soll ein gemeinsames strukturiertes Case-JSON aufgebaut werden.

Dieses enthält sinngemäß:

- Fallkontext
- Artefakte aus Dokumenten
- Artefakte aus Fotos
- Artefakte aus Videos
- Qualitätsbefunde
- offene Lücken oder Unsicherheiten

Dieses gemeinsame Case-Objekt ist die einheitliche Datengrundlage für die weiteren LLM-Schritte.

### 30. Validierung vor dem finalen Reasoning

Bevor das gemeinsame Case-Objekt an das finale Reasoning weitergegeben wird, muss eine Vorverarbeitung und Validierung stattfinden.

Dabei werden insbesondere:

- Dateien gelesen
- Inhalte extrahiert
- Artefakte erzeugt
- Qualitätsprobleme erkannt
- formale Fehler erkannt
- fehlende Pflichtbestandteile erkannt

Erst wenn diese Stufe erfolgreich genug war, geht das Case-Objekt an das eigentliche Reasoning-/Drafting-LLM.

### 31. Trennung von formaler und fachlicher Prüfung

Nicht jede Prüfung sollte durch das finale LLM erfolgen.

Die Aufteilung ist aktuell:

- formale Validität und technische Mindestanforderungen: deterministische Prüfungen und Validatoren
- fachliche Ausreichendheit und inhaltliche Lücken: LLM-gestützte Prüfung

### 32. Zentrale LLM-Logik auf gemeinsamem Case-Objekt

Es soll nicht für jedes Dateiformat ein völlig separater End-Workflow entstehen.

Stattdessen ist die bevorzugte Richtung:

- formatabhängige Vorverarbeitung
- danach gemeinsames strukturiertes Case-Objekt
- darauf zentrale LLM-gestützte Reasoning-Schritte

### 33. Mehrere LLM-Aufgaben auf derselben Datengrundlage

Die bevorzugte Logik ist nicht zwingend ein einziger Prompt für alles.

Stattdessen kann auf demselben Case-Objekt eine kleine Menge klar getrennter LLM-Aufgaben laufen, jeweils mit eigenem System Prompt.

Beispiele:

- Prüfen, ob die Datengrundlage fachlich ausreicht
- Gefährdungskandidaten erzeugen
- Rückfragen erzeugen
- GBU-Entwurf erzeugen

Kurzform:

Ein gemeinsames strukturiertes Case-JSON, aber je Workflow-Schritt individuelle System Prompts.

## Ergänzung: Grobe Systemkomponenten

### 34. Erste grobe Komponentensicht

Die bisherige gemeinsame Grobarchitektur umfasst:

- Frontend / UI
- Backend / App Backend
- AI Orchestrator
- Document Engine
- Photo Engine
- Video Engine
- Validation Layer
- Case Builder / Artifact Merger
- LLM Reasoning Layer
- LLM Provider Component
- Storage Layer

### 35. Rolle der Hauptkomponenten

Sehr grob verstanden:

- das Frontend bildet den Nutzerworkflow ab
- das Backend verwaltet Fälle, Nutzer, Status, Versionen und stößt AI-Prozesse an
- die Format-Engines verarbeiten die jeweiligen Nachweisarten
- die Validation Layer prüft technische und formale Eignung
- der Case Builder führt alles in ein gemeinsames Case-JSON zusammen
- die LLM Reasoning Layer führt die fachlichen LLM-Schritte aus
- die LLM Provider Component bindet das konkrete Modell technisch an
- die Storage Layer hält Dateien, Artefakte, Entwürfe und Historie

### 36. Bevorzugter grober Datenfluss

Der aktuell bevorzugte Grobfluss ist:

`UI -> Backend -> AI Orchestrator -> Format-Engines -> Validation / Case Builder -> LLM Reasoning -> Backend -> UI`
