# Joseph AI — Konzept für die AI-Service-Engine zur Gefährdungsbeurteilung

## 1. Produktkontext

Joseph AI ist ein Assistenzsystem zur Erstellung, Pflege und Fortschreibung von Gefährdungsbeurteilungen, kurz GBU.

Das Produkt soll nicht einfach aus hochgeladenen Dateien ein PDF generieren. Der Kern ist eine **lebende, evidenzbasierte Arbeitsbereich-Datenbasis**, aus der für konkrete Anlässe prüfbare, versionierte Gefährdungsbeurteilungen erzeugt werden.

Die Gefährdungsbeurteilung ist fachlich und rechtlich kein einmaliges Dokument, sondern ein fortlaufender Prozess: Arbeitsbereiche und Tätigkeiten erfassen, Gefährdungen ermitteln, Gefährdungen beurteilen, Schutzmaßnahmen festlegen, Maßnahmen durchführen, Wirksamkeit überprüfen sowie dokumentieren und fortschreiben. Die BG ETEM beschreibt die Gefährdungsbeurteilung ausdrücklich als fortlaufenden Prozess mit diesen Schritten. ([bgetem.de - BG ETEM][1])

Rechtlicher Ausgangspunkt in Deutschland ist insbesondere § 5 ArbSchG für die Beurteilung der mit der Arbeit verbundenen Gefährdungen und § 6 ArbSchG für die Dokumentation. ([Gesetze im Internet][2])

Daraus folgt für Joseph AI:

```text
Die AI ersetzt nicht die verantwortliche Person.
Die AI erzeugt einen evidenzbasierten, prüfbaren GBU-Entwurf.
Die finale GBU entsteht erst nach menschlichem Review und Freigabe.
```

---

## 2. Zielbild der AI-Service-Engine

Die Engine soll aus unterschiedlichen Inputs strukturierte, nachvollziehbare und überprüfbare Zwischenartefakte erzeugen.

Nicht:

```text
Video + PDF + Prompt → fertige GBU
```

Sondern:

```text
Arbeitsbereich-Datenbasis
+ aktuelle Erfassung
+ Dokumente
+ Video/Fotos
+ Messwerte
+ Rückfragen
+ Regel-/Quellenabgleich
+ menschlicher Review

→ GBU-Entwurf
→ Maßnahmenplan
→ Evidence Report
→ Gap Report
→ Review-Protokoll
→ finale versionierte GBU
```

Die AI-Service-Engine ist also primär:

```text
Ingestion Engine
+ Extraction Engine
+ Evidence Engine
+ Hazard Candidate Engine
+ Clarification Engine
+ Drafting Engine
+ Quality/Critic Engine
```

Sie ist **nicht** das finale System of Record. Das Backend bleibt verantwortlich für Nutzer, Organisationen, Arbeitsbereiche, Rechte, Freigaben, Versionierung, Audit-Trail und finale Exporte.

---

## 3. Grundarchitektur

Empfohlene Systemlogik:

```text
Frontend / Capture UX
        ↓
Backend / System of Record
        ↓
AI-Service Job API
        ↓
AI Orchestrator
        ↓
Asset Ingestion
        ↓
Document Intelligence
Video/Image Intelligence
Measurement Parser
        ↓
Evidence Graph
        ↓
Workspace Knowledge Base / Retrieval
        ↓
Applicability & Domain Engine
        ↓
Hazard Candidate Engine
        ↓
Clarification Engine
        ↓
User Answers / Review Corrections
        ↓
Risk & Measure Reasoning
        ↓
GBU Draft Engine
        ↓
Quality Critic
        ↓
Backend Review/Freigabe
        ↓
GBU Version + Exporte
```

Wichtig: Der AI-Service sollte asynchron arbeiten. Eine GBU-Analyse kann je nach Video, PDF-Anzahl und Dokumententiefe mehrere Verarbeitungsschritte haben. Das Backend startet Jobs, ruft Status und Ergebnisse ab oder erhält Callbacks/Webhooks.

---

# 4. Zentrale Datenebenen

Joseph AI braucht drei klar getrennte Datenebenen.

## 4.1 Arbeitsbereich-Datenbasis

Das ist das dauerhafte Gedächtnis eines Arbeitsbereichs.

Beispiele:

| Kategorie                  | Beispiele                                                             | Zweck                              |
| -------------------------- | --------------------------------------------------------------------- | ---------------------------------- |
| Standort                   | Gebäude, Etage, Raum, Halle, Labor, Werkstatt                         | räumliche Zuordnung                |
| Zonen                      | Verkehrsweg, Lagerfläche, Maschine, Gefahrstoffschrank                | präzise Gefährdungsverortung       |
| Tätigkeiten                | Reinigung, Montage, Verpackung, Laborarbeit, Wartung                  | fachliche Struktur der GBU         |
| Personengruppen            | Mitarbeitende, Azubis, Fremdfirmen, Besucher, Schwangere, Jugendliche | Schutzbedarfe                      |
| Arbeitsmittel              | Maschinen, Werkzeuge, Leitern, Regale, elektrische Geräte             | technische und mechanische Risiken |
| Gefahrstoffe               | Chemikalien, Reinigungsmittel, Stäube, Aerosole                       | Gefahrstoffbewertung               |
| Bestehende Schutzmaßnahmen | Absaugung, PSA, Sperrbereiche, Unterweisung, Not-Aus                  | Bewertung des Restrisikos          |
| Organisation               | Verantwortliche, Schichten, Wartung, Prüfzyklen                       | organisatorische Risiken           |
| Historie                   | alte GBUs, Unfälle, Beinaheunfälle, Maßnahmenstatus                   | Fortschreibung und Delta-Erkennung |

## 4.2 GBU-spezifische Erfassung

Das ist der aktuelle Snapshot für eine konkrete neue GBU.

Beispiele:

| Input              | Zweck                                                          |
| ------------------ | -------------------------------------------------------------- |
| Anlass             | Erstbeurteilung, Änderung, Unfall, neue Maschine, neuer Stoff  |
| Scope              | ganzer Arbeitsbereich oder bestimmte Tätigkeit, Maschine, Zone |
| aktuelles Video    | aktueller Realitätsinput                                       |
| Fotos              | Details, Etiketten, Maschinen, Mängel                          |
| neue Dokumente     | neue Betriebsanweisung, SDB, Prüfbericht                       |
| Messwerte          | Lärm, Beleuchtung, Temperatur, Luftqualität, Gefahrstoffwerte  |
| Nutzerantworten    | Häufigkeit, Dauer, Personenzahl, Schutzmaßnahmen               |
| Review-Korrekturen | menschliche Bestätigung, Änderung oder Ablehnung               |

## 4.3 AI-/Review-Artefakte

Das sind die internen Zwischenobjekte, die aus der Verarbeitung entstehen.

Beispiele:

| Artefakt                | Bedeutung                                         |
| ----------------------- | ------------------------------------------------- |
| Scene Map               | Video in Szenen/Zonen zerlegt                     |
| Keyframes               | relevante Standbilder aus Video                   |
| Observed Facts          | sichtbar erkannte Tatsachen                       |
| Extracted Facts         | aus Dokumenten extrahierte Tatsachen              |
| Inferred Facts          | abgeleitete, aber nicht direkt sichtbare Annahmen |
| Unknowns                | relevante Unklarheiten                            |
| Conflicts               | Widersprüche zwischen Quellen                     |
| Hazard Candidates       | mögliche Gefährdungen                             |
| Evidence Links          | Nachweise zu Video, Foto, Dokument, Antwort       |
| Clarification Questions | Rückfragen an Nutzer                              |
| Risk Assessment Drafts  | vorgeschlagene Bewertungen                        |
| Measure Suggestions     | vorgeschlagene Maßnahmen                          |
| Quality Report          | Vollständigkeit, Evidenz, Unsicherheiten          |
| Review Decisions        | akzeptiert, geändert, abgelehnt                   |
| Source Snapshot         | verwendete Quellen-, Regel- und Modellversionen   |

---

# 5. Input-Katalog für den AI-Service

Der AI-Service braucht nicht einfach Dateien. Er braucht einen **strukturierten Job-Kontext** vom Backend.

## 5.1 Minimaler Job-Input

```json
{
  "job_id": "job_123",
  "organization_id": "org_001",
  "workspace_id": "ws_001",
  "gbu_case_id": "case_001",
  "job_type": "full_gbu_analysis",
  "language": "de-DE",
  "scope": {
    "zones": ["zone_1", "zone_2"],
    "activities": ["activity_1", "activity_2"],
    "person_groups": ["employees", "visitors"]
  },
  "reason": "regular_review",
  "assets": [],
  "workspace_snapshot": {},
  "previous_gbu_versions": [],
  "domain_packages": [],
  "quality_mode": "strict"
}
```

## 5.2 Arbeitsbereich-Stammdaten

Diese Daten sollten dem AI-Service als Snapshot übergeben werden.

| Feld                     | Beschreibung                                             | Kritikalität          |
| ------------------------ | -------------------------------------------------------- | --------------------- |
| workspace_id             | eindeutige ID                                            | Pflicht               |
| Name des Arbeitsbereichs | z. B. „Werkstatt 1“                                      | Pflicht               |
| Standort                 | Gebäude, Etage, Raum                                     | Pflicht               |
| Zonen                    | räumliche Teilbereiche                                   | Hoch                  |
| Tätigkeiten              | Tätigkeiten im Scope                                     | Pflicht               |
| Personengruppen          | betroffene Gruppen                                       | Pflicht               |
| Arbeitsmittel            | Maschinen, Werkzeuge, Geräte                             | Hoch                  |
| Gefahrstoffe             | Stoffe/Gemische                                          | Hoch, falls vorhanden |
| bestehende Maßnahmen     | technische, organisatorische, personenbezogene Maßnahmen | Hoch                  |
| Verantwortliche          | Rollen/Personen für Maßnahmen und Review                 | Hoch                  |
| alte GBU-Versionen       | letzte freigegebene Versionen                            | Mittel bis hoch       |
| offene Maßnahmen         | Status, Fristen, Verantwortliche                         | Hoch                  |
| bekannte Vorfälle        | Unfälle, Beinaheunfälle, Mängel                          | Hoch                  |
| Prüfzyklen               | Wartung, Prüfung, Unterweisung                           | Mittel bis hoch       |

## 5.3 Dokumente

Jedes Dokument braucht Metadaten. Ein PDF ohne Kontext ist für den AI-Service deutlich weniger wertvoll.

| Dokumenttyp               | Beispiele                                        | Wichtige Metadaten                |
| ------------------------- | ------------------------------------------------ | --------------------------------- |
| Grundriss / Plan          | Fluchtplan, Raumplan, Verkehrswegeplan           | Zone, Gültigkeit, Version         |
| Sicherheitsdatenblatt     | Gefahrstoff-SDB                                  | Stoff, Version, Datum, Sprache    |
| Betriebsanweisung         | Maschine, Gefahrstoff, Arbeitsverfahren          | Tätigkeit, Arbeitsmittel, Version |
| Maschinenunterlagen       | Handbuch, CE, Wartung                            | Maschine, Hersteller, Datum       |
| Prüfberichte              | elektrische Prüfung, Leiterprüfung, Regalprüfung | Prüfdatum, Gültigkeit, Objekt     |
| Unterweisungen            | Nachweise, Schulungsunterlagen                   | Tätigkeit, Personengruppe, Datum  |
| Messberichte              | Lärm, Beleuchtung, Klima, Gefahrstoffe           | Messort, Einheit, Datum           |
| alte GBUs                 | Vorversionen                                     | Version, Freigabestatus           |
| SOPs / Arbeitsanweisungen | Reinigungsplan, Notfallablauf                    | Tätigkeit, Gültigkeit             |
| Unfall-/Mängelberichte    | Beinaheunfall, Auditmangel                       | Datum, Zone, Status               |

Für Gefahrstoffe sind Sicherheitsdatenblätter besonders wichtig. Die TRGS 400 nennt Sicherheitsdatenblätter als wichtigste Informationsquelle für die Gefährdungsbeurteilung bei Tätigkeiten mit Stoffen oder Gemischen und verlangt eine aktuelle Fassung; gleichzeitig sind Tätigkeiten, Arbeitsabläufe, Verfahren, Arbeits-, Betriebs- und Umgebungsbedingungen zu berücksichtigen. 

## 5.4 Video-Input

Ein Video sollte nicht nur als Datei verarbeitet werden. Es braucht eine Erfassungslogik.

### Empfohlene Video-Metadaten

```json
{
  "asset_id": "video_001",
  "type": "video",
  "workspace_id": "ws_001",
  "capture_session_id": "cap_001",
  "recorded_at": "2026-05-11T10:00:00Z",
  "duration_seconds": 420,
  "captured_by_role": "safety_manager",
  "zones_covered": ["zone_1", "zone_2"],
  "activities_shown": ["activity_1"],
  "audio_enabled": false,
  "privacy_mode": "faces_blurred",
  "storage_uri": "s3://..."
}
```

### Geführter Capture-Ablauf

Das Frontend sollte den Nutzer beim Video führen:

| Schritt                              | Ziel                                   |
| ------------------------------------ | -------------------------------------- |
| 1. Übersicht filmen                  | Gesamtlayout erkennen                  |
| 2. Zugänge und Verkehrswege zeigen   | Stolpern, Fluchtwege, Wegeführung      |
| 3. Arbeitsplätze/Zonen zeigen        | räumliche Gefährdungen                 |
| 4. Tätigkeiten vormachen             | reale Expositionen erkennen            |
| 5. Maschinen/Arbeitsmittel zeigen    | mechanische/elektrische Risiken        |
| 6. Gefahrstoffe und Etiketten zeigen | Gefahrstoffbezug                       |
| 7. Schutzmaßnahmen zeigen            | Absaugung, PSA, Not-Aus, Kennzeichnung |
| 8. offene Bereiche markieren         | gezielte Rückfragen ermöglichen        |

Datenschutz ist hier zentral. Die BfDI bewertet Videoüberwachung von Beschäftigten am Arbeitsplatz als schweren Eingriff in Persönlichkeitsrechte und weist auf enge Grenzen, Transparenz und Informationspflichten hin. Joseph sollte daher keine permanente Überwachung bauen, sondern eine zweckgebundene, geführte Arbeitsschutz-Erfassung mit Privacy-by-Design, möglichst ohne Leistungs- oder Verhaltenskontrolle einzelner Beschäftigter. ([BfDI][3])

---

# 6. Output-Katalog des AI-Service

Der AI-Service sollte mehrere Output-Typen liefern, nicht nur einen GBU-Text.

## 6.1 Interne Outputs an das Backend

| Output                   | Zweck                                                 |
| ------------------------ | ----------------------------------------------------- |
| Analysis Status          | Job-Fortschritt, Fehler, Warnungen                    |
| Asset Quality Report     | Videoqualität, OCR-Qualität, fehlende Metadaten       |
| Scene Map                | Videoabschnitte, Zonen, Keyframes                     |
| Observations             | sichtbare oder extrahierte Fakten                     |
| Extracted Document Facts | strukturierte Dokumentinformationen                   |
| Unknowns                 | relevante Unklarheiten                                |
| Conflicts                | Widersprüche zwischen Video, Dokumenten, Antworten    |
| Hazard Candidates        | mögliche Gefährdungen                                 |
| Clarification Questions  | Rückfragen an Nutzer                                  |
| Applicability Map        | welche Fachmodule/Regelpakete gelten                  |
| Draft Risk Assessments   | Bewertungsentwürfe                                    |
| Measure Suggestions      | Maßnahmenvorschläge                                   |
| Draft GBU Object         | strukturierter GBU-Entwurf                            |
| Quality Report           | Evidenzabdeckung, Vollständigkeit, Risiken            |
| Critic Report            | AI-interne Prüfung des Entwurfs                       |
| Source Snapshot          | verwendete Modell-, Prompt-, Regel- und Quellenstände |

## 6.2 User-facing Outputs

| Output             | Nutzen                                             |
| ------------------ | -------------------------------------------------- |
| Datenbasis-Check   | zeigt vorhandene und fehlende Daten                |
| Rückfragenliste    | priorisierte Fragen zur Qualitätsverbesserung      |
| GBU-Entwurf        | strukturierte Gefährdungsbeurteilung               |
| Maßnahmenplan      | konkrete Aufgaben mit Fristen und Verantwortlichen |
| Evidence Report    | jede Aussage mit Quelle                            |
| Gap-/Mängelliste   | fehlende Daten, Widersprüche, offene Punkte        |
| Delta Report       | Änderungen gegenüber letzter GBU                   |
| Management Summary | Kurzfassung für Führungsebene                      |
| Review-Protokoll   | wer hat was bestätigt/geändert/abgelehnt           |
| Freigabeprotokoll  | finale Verantwortungsübernahme                     |
| Exportpaket        | PDF, DOCX, JSON, CSV, API                          |

Die BAuA weist darauf hin, dass vorhandene betriebliche Unterlagen wie Sicherheitsdatenblätter, Messprotokolle, Betriebsanweisungen, Explosionsschutzdokumente und Prüfprotokolle in die Dokumentation einbezogen werden können, aber arbeitsplatz- bzw. tätigkeitsbezogen zugeordnet sein müssen. Außerdem sollten Verantwortliche und Realisierungstermine für Maßnahmen dokumentiert werden; elektronische Dokumentation muss verfügbar und gegen unautorisierte Änderungen geschützt sein. ([BAuA][4])

Daraus folgt: **Versionierung, Audit-Log, Rechtekonzept und Schutz gegen unautorisierte Änderungen sind Produktkern.**

---

# 7. Interne Artefakte und Datenobjekte

## 7.1 Observation

Eine Observation ist eine beobachtete oder extrahierte Tatsache.

```json
{
  "observation_id": "obs_001",
  "type": "observed_fact",
  "statement": "Ein Kabel liegt quer über einem Verkehrsweg.",
  "source": {
    "asset_id": "video_001",
    "source_type": "video",
    "timestamp_start": "00:01:34",
    "timestamp_end": "00:01:39",
    "keyframe_id": "frame_472"
  },
  "zone_id": "zone_entrance",
  "related_activity_ids": ["activity_material_transport"],
  "confidence": 0.87,
  "review_status": "unreviewed"
}
```

## 7.2 Extracted Document Fact

```json
{
  "fact_id": "docfact_001",
  "document_id": "sdb_001",
  "document_type": "safety_data_sheet",
  "statement": "Das Produkt ist als entzündbar gekennzeichnet.",
  "source_location": {
    "page": 2,
    "section": "2.2 Kennzeichnungselemente"
  },
  "related_substance_id": "substance_001",
  "confidence": 0.92,
  "review_status": "unreviewed"
}
```

## 7.3 Unknown

```json
{
  "unknown_id": "unk_001",
  "question_needed": "Wie häufig wird der Verkehrsweg pro Schicht genutzt?",
  "reason": "Die Häufigkeit beeinflusst die Priorisierung der Stolpergefährdung.",
  "related_observations": ["obs_001"],
  "priority": "high",
  "blocks_finalization": false
}
```

## 7.4 Conflict

```json
{
  "conflict_id": "conf_001",
  "type": "document_vs_video",
  "description": "Die letzte GBU beschreibt den Verkehrsweg als frei. Im aktuellen Video ist ein Hindernis sichtbar.",
  "sources": [
    {
      "type": "previous_gbu",
      "gbu_version_id": "gbu_2025_01"
    },
    {
      "type": "video",
      "asset_id": "video_001",
      "timestamp": "00:01:34"
    }
  ],
  "severity": "medium",
  "requires_review": true
}
```

## 7.5 Hazard Candidate

```json
{
  "hazard_candidate_id": "haz_001",
  "hazard_category": "stolpern_stuerzen",
  "specific_hazard": "Stolpergefahr durch Kabel im Verkehrsweg",
  "affected_zones": ["zone_entrance"],
  "affected_activities": ["activity_material_transport"],
  "affected_person_groups": ["employees", "visitors"],
  "evidence": ["obs_001"],
  "unknowns": ["unk_001"],
  "confidence": 0.84,
  "status": "candidate"
}
```

## 7.6 Clarification Question

```json
{
  "question_id": "q_001",
  "text": "Wird dieser Verkehrsweg regelmäßig von Mitarbeitenden oder Besuchern genutzt?",
  "reason": "Die Nutzungshäufigkeit ist für die Bewertung der Stolpergefährdung relevant.",
  "priority": "critical",
  "answer_type": "single_choice",
  "options": [
    "Mehrmals täglich",
    "Täglich",
    "Wöchentlich",
    "Selten",
    "Unbekannt"
  ],
  "related_hazard_candidates": ["haz_001"],
  "blocks_finalization": true
}
```

## 7.7 Draft Risk Assessment

```json
{
  "risk_assessment_id": "risk_001",
  "hazard_candidate_id": "haz_001",
  "severity": "mittel",
  "probability": "gelegentlich",
  "priority": "hoch",
  "uncertainty": "mittel",
  "reasoning_summary": "Das Kabel liegt im Verkehrsweg; die Nutzungshäufigkeit ist noch nicht bestätigt.",
  "evidence": ["obs_001"],
  "requires_human_review": true
}
```

## 7.8 Measure Suggestion

```json
{
  "measure_id": "measure_001",
  "hazard_candidate_id": "haz_001",
  "measure": "Kabel aus dem Verkehrsweg entfernen oder durch eine geeignete Kabelbrücke sichern.",
  "measure_type": "technical_or_organizational",
  "responsible_role_suggestion": "Bereichsverantwortliche Person",
  "due_date_suggestion": "kurzfristig",
  "effectiveness_check": "Sichtprüfung nach Umsetzung und erneute Kontrolle bei nächster Begehung.",
  "evidence": ["obs_001"],
  "review_status": "needs_review"
}
```

---

# 8. Verarbeitungspipeline

## Schritt 1: Job Intake

Der AI-Service erhält vom Backend:

```text
GBU Case
Scope
Arbeitsbereich-Snapshot
Asset-Referenzen
Dokumentenmetadaten
alte GBU-Versionen
Nutzerantworten
Review-Status
Domain Packages
```

Der Service prüft zuerst, ob die Mindestdaten vorhanden sind.

## Schritt 2: Asset Quality Check

Prüfungen:

| Asset     | Qualitätsprüfung                                                    |
| --------- | ------------------------------------------------------------------- |
| Video     | Dauer, Auflösung, Verwacklung, Licht, Tonstatus, Keyframe-Abdeckung |
| Foto      | Schärfe, OCR-Lesbarkeit, Metadaten                                  |
| PDF       | OCR-fähig, Seitenzahl, Sprache, Dokumenttyp                         |
| SDB       | Aktualität, Vollständigkeit, Stoffzuordnung                         |
| Messwerte | Einheit, Datum, Messort, Plausibilität                              |
| alte GBU  | Version, Freigabestatus, Scope-Kompatibilität                       |

Output:

```json
{
  "asset_quality": {
    "video_001": {
      "quality": "usable",
      "warnings": ["Einige Etiketten sind nicht lesbar."]
    },
    "sdb_001": {
      "quality": "needs_review",
      "warnings": ["Dokumentversion älter als 3 Jahre."]
    }
  }
}
```

## Schritt 3: Document Intelligence

Aufgaben:

```text
Dokumenttyp erkennen
Text extrahieren
Tabellen extrahieren
relevante Abschnitte finden
Entitäten extrahieren
Dokument mit Arbeitsbereich verknüpfen
Widersprüche erkennen
```

Beispiele für extrahierte Entitäten:

```text
Gefahrstoffname
CAS-Nummer
H-Sätze/P-Sätze
PSA-Hinweise
Lagerbedingungen
Erste-Hilfe-Hinweise
Maschinentyp
Prüfdatum
Unterweisungsdatum
Wartungsintervall
Messwert
Grenzwertbezug
```

## Schritt 4: Video/Image Intelligence

Aufgaben:

```text
Video in Szenen zerlegen
Keyframes auswählen
Zonen erkennen oder vorschlagen
Objekte erkennen
Texte/Etiketten per OCR lesen
Tätigkeiten erkennen
Schutzmaßnahmen erkennen
offensichtliche Gefährdungen erkennen
Unsicherheiten markieren
```

Beispiele für mögliche Observations:

```text
Kabel im Verkehrsweg sichtbar
Fluchtwegmarkierung teilweise verdeckt
Gefahrstoffbehälter mit Etikett sichtbar
Leiter wird genutzt
PSA wird getragen
Absaugung sichtbar, Betriebszustand unklar
Regal mit Lastkennzeichnung sichtbar
Not-Aus-Schalter sichtbar
Bodenfläche nass oder reflektierend
Arbeitsplatz wirkt eng
```

Wichtig: Die AI darf Personen nicht identifizieren. Sie sollte keine individuellen Leistungs- oder Verhaltensprofile erzeugen.

## Schritt 5: Entity Linking

Der Service verbindet erkannte Dinge mit vorhandener Datenbasis.

Beispiel:

```text
Video erkennt: gelber Kanister mit Etikett
Dokumente enthalten: SDB für Reinigungsmittel X
Arbeitsbereich enthält: Gefahrstoff Reinigungsmittel X
→ Link: Kanister wahrscheinlich Stoff X
→ Unsicherheit: Etikett nicht vollständig lesbar
→ Rückfrage: Ist der sichtbare Kanister Reinigungsmittel X?
```

## Schritt 6: Evidence Graph

Alle Aussagen werden als Claims mit Quellen gespeichert.

Kategorien:

| Claim-Typ      | Bedeutung                        |
| -------------- | -------------------------------- |
| observed_fact  | direkt sichtbar                  |
| extracted_fact | aus Dokument extrahiert          |
| answered_fact  | vom Nutzer beantwortet           |
| inferred_fact  | abgeleitet, unsicher             |
| rule_fact      | aus Domain Package / Regelquelle |
| reviewed_fact  | menschlich bestätigt             |

Grundregel:

```text
Keine relevante Behauptung ohne Evidence Link.
Keine Maßnahme ohne Gefährdungsbezug.
Keine finale Aussage ohne Review-Status.
```

## Schritt 7: Applicability Engine

Dieses Modul entscheidet, welche Fachlogiken relevant sind.

Beispiele:

| Erkannt               | Aktiviere Fachmodul                        |
| --------------------- | ------------------------------------------ |
| Gefahrstoff vorhanden | Gefahrstoffbewertung                       |
| Leiter sichtbar       | Absturz / Arbeitsmittel                    |
| Bildschirmarbeit      | Ergonomie / Bildschirmarbeitsplatz         |
| Lagerregale           | Lager, Lasten, Verkehrswege                |
| Maschine              | mechanische Gefährdungen, Not-Aus, Wartung |
| Lärm-Messwert         | Lärm                                       |
| Fluchtweg             | Arbeitsstätte / Notfall                    |
| Reinigungsarbeiten    | Rutschgefahr, Gefahrstoffe, Hautschutz     |
| Fremdfirmen           | Koordination / Organisation                |

## Schritt 8: Hazard Candidate Generation

Aus Observations, Dokumenten, Tätigkeiten und Domain Packages werden Gefährdungskandidaten erzeugt.

Beispiel:

```text
Observation:
Kabel im Verkehrsweg.

Activity:
Materialtransport.

Person Groups:
Mitarbeitende, Besucher.

Hazard Candidate:
Stolper-/Sturzgefährdung durch Hindernis im Verkehrsweg.

Unknown:
Wie häufig wird der Verkehrsweg genutzt?

Measure Suggestion:
Kabel entfernen, anders verlegen oder sichern.
```

## Schritt 9: Clarification Engine

Die Engine stellt priorisierte Rückfragen.

Rückfragen sollen nicht generisch sein, sondern aus konkreten Unsicherheiten entstehen.

Prioritäten:

| Priorität | Bedeutung                               |
| --------- | --------------------------------------- |
| Critical  | Ohne Antwort keine belastbare Bewertung |
| High      | Antwort verbessert Bewertung stark      |
| Medium    | wichtig für Maßnahmenplanung            |
| Low       | Detailverbesserung                      |

Beispiel:

```json
{
  "priority": "critical",
  "question": "Ist die Absaugung während dieser Tätigkeit immer eingeschaltet?",
  "reason": "Eine Absaugung ist sichtbar, aber ihr Betriebszustand ist im Video nicht erkennbar.",
  "blocks_finalization": true
}
```

## Schritt 10: Risk & Measure Reasoning

Die Engine erstellt Bewertungs- und Maßnahmenvorschläge.

Jede Bewertung braucht:

```text
Gefährdung
Tätigkeit
Zone
betroffene Personengruppen
vorhandene Schutzmaßnahmen
Evidenz
Unsicherheiten
Bewertung
Maßnahmenvorschläge
Verantwortliche
Fristen
Wirksamkeitsprüfung
```

Die Risikomethode sollte konfigurierbar sein. Nicht jeder Kunde nutzt dieselbe Matrix. Der AI-Service sollte daher keine feste, nicht änderbare Risikomatrix hart codieren.

## Schritt 11: GBU Draft Generation

Der Entwurf wird als strukturiertes JSON erzeugt, nicht als Fließtext-PDF.

```json
{
  "gbu_draft_id": "draft_001",
  "workspace_id": "ws_001",
  "case_id": "case_001",
  "version": "0.1-draft",
  "scope": {
    "activities": ["activity_1"],
    "zones": ["zone_1"],
    "person_groups": ["employees"]
  },
  "hazards": [],
  "measures": [],
  "open_points": [],
  "quality_report": {},
  "source_snapshot": {},
  "review_status": "draft"
}
```

PDF, DOCX und andere Exporte sollten erst aus diesem strukturierten Objekt generiert werden.

## Schritt 12: Quality Critic

Ein separates Prüfmodul prüft den Entwurf.

Prüffragen:

```text
Gibt es Behauptungen ohne Evidenz?
Gibt es Maßnahmen ohne Gefährdung?
Fehlen Tätigkeiten, Zonen oder Personengruppen?
Sind offene Unsicherheiten sichtbar?
Gibt es Widersprüche zwischen Quellen?
Wurden kritische Rückfragen ignoriert?
Sind Maßnahmen zu generisch?
Fehlen Verantwortliche oder Fristen?
Ist die Wirksamkeitsprüfung definiert?
Ist der Scope klar?
Wurde eine alte GBU korrekt berücksichtigt?
```

Output:

```json
{
  "critic_report": {
    "overall_status": "needs_revision",
    "issues": [
      {
        "severity": "high",
        "type": "missing_evidence",
        "message": "Die Maßnahme zur Absaugung hat keine verknüpfte Evidenz.",
        "related_object_id": "measure_004"
      }
    ]
  }
}
```

---

# 9. Qualitätsgates

## Gate 1: Input Completeness Gate

Vor einer GBU-Erstellung prüft der AI-Service:

```text
Ist der Arbeitsbereich definiert?
Sind Tätigkeiten vorhanden?
Sind Personengruppen vorhanden?
Gibt es aktuelle Erfassung?
Sind relevante Dokumente vorhanden?
Sind Gefahrstoffe mit SDB verknüpft?
Sind bestehende Schutzmaßnahmen bekannt?
Sind Verantwortliche bekannt?
```

Ergebnis:

```text
Analyse möglich
Analyse eingeschränkt möglich
Analyse blockiert
```

Beispiel:

```json
{
  "input_completeness": {
    "status": "restricted",
    "score": 0.71,
    "critical_missing": [
      "Sicherheitsdatenblatt für Gefahrstoff X fehlt.",
      "Betroffene Personengruppen nicht angegeben."
    ],
    "recommended_next_actions": [
      "SDB hochladen",
      "Personengruppen beantworten"
    ]
  }
}
```

## Gate 2: Evidence Coverage Gate

Jede relevante Aussage muss mindestens eine Quelle haben:

```text
Video/F Foto
Dokument
Messwert
Nutzerantwort
alte freigegebene GBU
Domain Package / Regelquelle
```

Aussagen ohne Quelle werden nicht als finale Aussage zugelassen.

## Gate 3: Uncertainty Gate

Unsichere Punkte dürfen nicht versteckt werden.

Regel:

```text
Wenn die AI etwas nicht sicher beurteilen kann,
muss sie es als Unknown oder Clarification Question ausgeben.
```

## Gate 4: Conflict Gate

Widersprüche müssen sichtbar werden.

Beispiele:

```text
Dokument sagt: Maschine hat Schutzabdeckung.
Video zeigt: Schutzabdeckung offen oder nicht sichtbar.

Alte GBU sagt: Gefahrstoff nicht mehr im Einsatz.
Video zeigt: Behälter mit Gefahrstoffetikett.

Prüfbericht sagt: Regal geprüft.
Foto zeigt: beschädigter Regalträger.
```

## Gate 5: Critical Question Gate

Kritische Rückfragen können die Finalisierung blockieren.

Beispiel:

```text
Gefahrstoff sichtbar, aber kein SDB vorhanden.
→ keine finale Gefahrstoffbewertung ohne Hinweis/Blocker.
```

## Gate 6: Draft Structure Gate

Der Entwurf muss vollständig strukturiert sein.

Pflichtfelder je Gefährdung:

```text
Gefährdung
Tätigkeit
Zone
Personengruppe
Evidenz
bestehende Maßnahmen
Bewertung
empfohlene Maßnahmen
Verantwortliche Rolle
Frist
Wirksamkeitsprüfung
Review-Status
Unsicherheiten
```

## Gate 7: Human Review Gate

Keine finale GBU ohne Review.

Review-Status:

```text
unreviewed
accepted
edited
rejected
needs_more_info
approved
archived
superseded
```

Der Arbeitgeber bzw. die verantwortliche Person bleibt fachlich verantwortlich. Joseph sollte daher nie als autonomer rechtlicher Entscheider auftreten, sondern als Assistenzsystem für prüfbare Entwürfe.

## Gate 8: Audit & Source Snapshot Gate

Jede GBU-Version braucht:

```text
verwendete Assets
verwendete Dokumente
verwendete Antworten
verwendete Domain Packages
Modellversionen
Promptversionen
Regel-/Quellenstände
Review-Entscheidungen
Exportzeitpunkt
Freigabeperson
```

---

# 10. Anforderungen an AI-Qualität und Compliance-by-Design

Unabhängig von der späteren rechtlichen Einordnung sollte Joseph die Engine nach hohen Anforderungen an Transparenz, Nachvollziehbarkeit, Datenqualität, Protokollierung, menschliche Aufsicht, Robustheit und Cybersicherheit bauen. Die Bundesnetzagentur beschreibt für Hochrisiko-KI-Systeme unter anderem Anforderungen an Risikomanagement, Datenqualität, technische Dokumentation, Protokollierung, transparente Verwendung, menschliche Aufsicht, Genauigkeit, Robustheit und Cybersicherheit; die konkrete Einstufung hängt vom Verwendungszweck ab. ([Bundesnetzagentur][5])

Auch die BfDI betont für KI-Systeme unter der KI-Verordnung technische Dokumentation, Protokollierungsfunktion, Risikomanagement, Transparenz und menschliche Aufsicht; außerdem bleibt die DSGVO technologieneutral relevant. ([BfDI][6])

Für Joseph bedeutet das als Engineering-Prinzip:

```text
Transparenz vor Black Box.
Review vor Autonomie.
Evidenz vor Behauptung.
Rückfrage vor Annahme.
Versionierung vor Überschreiben.
Audit vor Vertrauen.
```

---

# 11. Modellstrategie

Der AI-Service sollte nicht aus einem einzigen LLM bestehen.

## 11.1 Empfohlene Komponenten

| Aufgabe                | Technologie                                   |
| ---------------------- | --------------------------------------------- |
| Video-Szenenerkennung  | Computer Vision / Multimodal Model            |
| Keyframe-Auswahl       | CV-Heuristiken + Embeddings                   |
| Bildbeschreibung       | Multimodal Model                              |
| OCR aus Bildern/Videos | OCR Engine                                    |
| PDF-Extraktion         | OCR + Layout Parser                           |
| Dokumentklassifikation | ML Classifier / LLM                           |
| SDB-Parsing            | regelgestützt + LLM mit Schema                |
| Entitätsextraktion     | LLM + Validator                               |
| semantische Suche      | Vector DB / RAG                               |
| Regelanwendung         | Domain Rule Engine                            |
| Gefährdungskandidaten  | RAG + Reasoning Model                         |
| Rückfragen             | LLM                                           |
| Maßnahmenvorschläge    | LLM + Templates                               |
| Qualitätsprüfung       | deterministische Validatoren + zweites Modell |
| Exportformulierung     | LLM, aber auf Basis strukturierter Daten      |

## 11.2 Model Registry

Jede AI-Ausgabe muss Modell- und Promptversion kennen.

```json
{
  "model_info": {
    "provider": "openai",
    "model": "example-model",
    "model_version": "2026-05-01",
    "prompt_template": "hazard_candidate_v0.4.2",
    "domain_package": "workshop-basic-de@0.2.0"
  }
}
```

## 11.3 Schema-first statt Freitext

Alle AI-Ausgaben müssen gegen JSON Schemas validiert werden.

Regel:

```text
AI darf Freitext erzeugen,
aber Backend/AI-Service akzeptiert nur validierte strukturierte Outputs.
```

---

# 12. Domain Packages

Ein Domain Package ist ein versioniertes Fachpaket.

Beispielstruktur:

```text
domain-packages/
├── office-basic-de/
│   ├── hazard_taxonomy.yaml
│   ├── required_inputs.yaml
│   ├── clarification_questions.yaml
│   ├── measure_templates.yaml
│   ├── quality_rules.yaml
│   └── evaluation_cases/
├── workshop-basic-de/
├── warehouse-basic-de/
├── cleaning-basic-de/
├── hazardous-substances-basic-de/
└── lab-basic-de/
```

## Inhalt eines Domain Packages

| Datei                        | Zweck                               |
| ---------------------------- | ----------------------------------- |
| hazard_taxonomy.yaml         | Gefährdungskategorien               |
| required_inputs.yaml         | Pflichtdaten je Scope               |
| applicability_rules.yaml     | wann gilt welches Modul             |
| clarification_questions.yaml | typische Rückfragen                 |
| measure_templates.yaml       | Maßnahmenbausteine                  |
| document_requirements.yaml   | benötigte Dokumente                 |
| quality_rules.yaml           | Blocker, Warnungen, Mindestqualität |
| evaluation_cases             | Testfälle für Regression            |

## Beispiel: required_inputs.yaml

```yaml
domain: hazardous-substances-basic-de
required_inputs:
  - substance_name
  - activity
  - used_quantity
  - frequency
  - exposure_route
  - safety_data_sheet
  - existing_measures
  - storage_conditions
  - affected_person_groups
critical_blockers:
  - missing_safety_data_sheet
  - unknown_activity
  - unknown_exposure_route
```

## Beispiel: quality_rules.yaml

```yaml
rules:
  - id: no_hazard_without_activity
    severity: high
    description: Gefährdung muss einer Tätigkeit zugeordnet sein.

  - id: no_measure_without_hazard
    severity: high
    description: Maßnahme muss auf eine konkrete Gefährdung verweisen.

  - id: dangerous_substance_requires_sdb
    severity: critical
    description: Gefahrstoffbewertung benötigt aktuelles Sicherheitsdatenblatt oder sichtbaren Hinweis auf fehlende Datengrundlage.
```

---

# 13. Datenmodell

## Kernobjekte

```text
Organization
Workspace
Arbeitsbereich
Zone
Activity
PersonGroup
WorkEquipment
Substance
ExistingMeasure
Document
EvidenceAsset
CaptureSession
Video
Photo
Measurement
Observation
ExtractedFact
InferredFact
Unknown
Conflict
HazardCandidate
ClarificationQuestion
ClarificationAnswer
RiskAssessmentDraft
MeasureSuggestion
GBUCase
GBUDraft
GBUVersion
ReviewDecision
ExportArtifact
AuditEvent
SourceSnapshot
```

## Wichtige Unterscheidung

```text
Arbeitsbereich = langlebige Realität
GBU Case = konkreter Anlass / Prozess
GBU Version = dokumentierter Bewertungsstand
Evidence Asset = Beweisstück
Observation = erkannte Tatsache
Hazard Candidate = mögliche Gefährdung
Risk Assessment = Bewertungsvorschlag
Measure = konkrete Schutzmaßnahme
Review Decision = menschliche Entscheidung
```

---

# 14. API-Konzept

## 14.1 Analyse starten

```http
POST /internal/v1/ai/jobs
```

```json
{
  "job_type": "full_gbu_analysis",
  "organization_id": "org_001",
  "workspace_id": "ws_001",
  "gbu_case_id": "case_001",
  "scope": {
    "zones": ["zone_1"],
    "activities": ["activity_1"],
    "person_groups": ["employees"]
  },
  "assets": [
    {
      "asset_id": "video_001",
      "type": "video",
      "signed_url": "https://..."
    },
    {
      "asset_id": "doc_001",
      "type": "safety_data_sheet",
      "signed_url": "https://..."
    }
  ],
  "workspace_snapshot": {},
  "previous_gbu_versions": [],
  "domain_packages": [
    "workshop-basic-de@0.2.0",
    "hazardous-substances-basic-de@0.1.0"
  ],
  "quality_mode": "strict",
  "callback_url": "https://backend/joseph/ai-callback"
}
```

## 14.2 Job-Status abrufen

```http
GET /internal/v1/ai/jobs/{job_id}
```

```json
{
  "job_id": "job_123",
  "status": "running",
  "current_stage": "video_analysis",
  "progress": 0.42,
  "warnings": []
}
```

## 14.3 Analyseergebnis abrufen

```http
GET /internal/v1/ai/jobs/{job_id}/result
```

```json
{
  "job_id": "job_123",
  "status": "completed",
  "observations": [],
  "extracted_facts": [],
  "unknowns": [],
  "conflicts": [],
  "hazard_candidates": [],
  "clarification_questions": [],
  "quality_report": {},
  "source_snapshot": {}
}
```

## 14.4 GBU-Draft erzeugen

```http
POST /internal/v1/ai/gbu-drafts
```

```json
{
  "gbu_case_id": "case_001",
  "accepted_observation_ids": ["obs_001"],
  "accepted_answer_ids": ["ans_001"],
  "hazard_candidate_ids": ["haz_001"],
  "draft_mode": "strict"
}
```

## 14.5 Critic Report erzeugen

```http
POST /internal/v1/ai/quality/critic
```

```json
{
  "gbu_draft_id": "draft_001",
  "checks": [
    "evidence_coverage",
    "missing_fields",
    "conflicts",
    "generic_measures",
    "unanswered_critical_questions"
  ]
}
```

---

# 15. Qualitätsmetriken

Für hohe Qualität braucht Joseph eine eigene Evaluation Suite.

## 15.1 Gold-Standard-Testfälle

Jeder Testfall sollte enthalten:

```text
Arbeitsbereichsdaten
Video/Fotos
Dokumente
alte GBU
erwartete Observations
erwartete Gefährdungen
erwartete Rückfragen
erwartete Maßnahmen
kritische No-Go-Fehler
```

## 15.2 Metriken

| Metrik                  | Bedeutung                                 |
| ----------------------- | ----------------------------------------- |
| Observation Recall      | erkennt die AI relevante sichtbare Dinge? |
| Observation Precision   | erfindet die AI Dinge?                    |
| Hazard Recall           | findet sie wichtige Gefährdungen?         |
| Critical Miss Rate      | übersieht sie kritische Gefährdungen?     |
| False Positive Rate     | schlägt sie irrelevante Gefährdungen vor? |
| Evidence Coverage       | wie viele Aussagen haben Quellen?         |
| Clarification Quality   | stellt sie die richtigen Rückfragen?      |
| Measure Specificity     | sind Maßnahmen konkret genug?             |
| Review Correction Rate  | wie viel muss der Mensch korrigieren?     |
| Conflict Detection Rate | erkennt sie Widersprüche?                 |
| Draft Completeness      | sind alle Pflichtfelder gefüllt?          |
| Traceability Score      | ist alles nachvollziehbar?                |

Die wichtigste Metrik:

```text
Critical Miss Rate.
```

Bei Arbeitsschutz ist es besser, eine sinnvolle Rückfrage zu viel zu stellen als eine kritische Gefährdung zu übersehen.

## 15.3 Mindestanforderungen für Production Readiness

Für den MVP sollten Zielwerte definiert werden, zum Beispiel:

```text
100 % der finalen Gefährdungen haben Evidence Links.
0 finale Gefährdungen ohne Review-Status.
0 Maßnahmen ohne Gefährdungsbezug.
0 finale Gefahrstoffbewertungen ohne SDB, Ersatzquelle oder klaren Warnhinweis.
Alle kritischen Rückfragen blockieren Freigabe, bis sie beantwortet oder bewusst übergangen wurden.
Jeder Export enthält Source Snapshot und Version.
```

---

# 16. Datenschutz, Security und Safety

## 16.1 Datenschutzprinzipien

Joseph verarbeitet potenziell sensible Arbeitsplatzdaten und möglicherweise personenbezogene Daten aus Videos/Fotos. Deshalb:

```text
keine Identifikation einzelner Personen
keine Gesichtserkennung
keine Leistungsbewertung
keine Verhaltensprofile
keine permanente Überwachung
Privacy-by-Design
Datenminimierung
Zweckbindung
Mandantentrennung
Löschkonzept
```

## 16.2 Technische Maßnahmen

| Bereich          | Maßnahme                                                  |
| ---------------- | --------------------------------------------------------- |
| Speicherung      | Verschlüsselung at rest                                   |
| Übertragung      | TLS                                                       |
| Zugriff          | Service-to-Service Auth, RBAC                             |
| Mandanten        | harte Tenant-Isolation                                    |
| Videos           | optional Face Blur / Person Blur                          |
| Logs             | keine unnötigen personenbezogenen Inhalte                 |
| Modelle          | kein Training auf Kundendaten ohne explizite Vereinbarung |
| Retention        | konfigurierbare Aufbewahrungsfristen                      |
| Audit            | jede AI- und Review-Aktion protokollieren                 |
| Prompt Injection | Dokumente als untrusted input behandeln                   |
| Export           | nur freigegebene Versionen als final markieren            |

## 16.3 Safety-Regeln für AI-Ausgaben

Die AI darf nicht:

```text
behaupten, eine GBU sei rechtlich sicher
menschlichen Review ersetzen
unsichere Punkte als sicher darstellen
fehlende Daten verschweigen
Personen identifizieren
Beschäftigte bewerten
Quellen erfinden
Paragraphen erfinden
Maßnahmen ohne Begründung vorschlagen
```

Die AI muss:

```text
Unsicherheiten offenlegen
Rückfragen stellen
Evidenz verlinken
Konflikte markieren
Review verlangen
Quellenstände dokumentieren
```

---

# 17. Source- und Knowledge-Strategie

Joseph sollte keine zufälligen Webquellen als fachliche Basis verwenden.

## 17.1 Zugelassene Quellentypen

```text
Gesetze und Verordnungen
BAuA
DGUV / Berufsgenossenschaften
TRGS / TRBS / ASR
offizielle Behördeninformationen
Herstellerunterlagen
Kundendokumente
freigegebene interne Vorlagen
lizenzierte Normen, falls vorhanden
```

## 17.2 Nicht verwenden

```text
Boulevardmedien
unsichere Blogs
ungeprüfte Foren
nicht autorisierte Zusammenfassungen
veraltete PDFs ohne Stand
Quellen ohne Herausgeber
```

## 17.3 Source Snapshot

Jede GBU-Version braucht einen Source Snapshot:

```json
{
  "source_snapshot_id": "snapshot_001",
  "created_at": "2026-05-11T12:00:00Z",
  "domain_packages": [
    "workshop-basic-de@0.2.0"
  ],
  "documents": [
    {
      "document_id": "sdb_001",
      "version": "2025-11-03",
      "hash": "sha256:..."
    }
  ],
  "models": [
    {
      "task": "hazard_generation",
      "model": "example-model",
      "version": "2026-05-01"
    }
  ],
  "prompts": [
    {
      "template": "hazard_candidate_v0.4.2",
      "hash": "sha256:..."
    }
  ]
}
```

---

# 18. Fehlerfälle und Fallbacks

## 18.1 Typische Fehlerfälle

| Fehler                         | Verhalten                                               |
| ------------------------------ | ------------------------------------------------------- |
| Video zu schlecht              | Warnung + neue Aufnahme empfehlen                       |
| Etikett nicht lesbar           | Rückfrage oder Foto anfordern                           |
| SDB fehlt                      | Gefahrstoffbewertung blockieren oder stark einschränken |
| Dokument widersprüchlich       | Conflict erzeugen                                       |
| Scope unklar                   | Rückfrage stellen                                       |
| alte GBU passt nicht zum Scope | nur als Historie verwenden                              |
| AI-Ausgabe invalid             | neu generieren oder manuell flaggen                     |
| Modell nicht verfügbar         | Fallback-Modell oder Job pausieren                      |
| Kostenlimit erreicht           | Teilanalyse + Warnung                                   |
| Datenschutzrisiko              | Asset sperren oder Anonymisierung verlangen             |

## 18.2 Fallback-Regel

```text
Wenn die AI nicht sicher ist:
nicht raten,
sondern Unknown, Conflict oder Clarification Question erzeugen.
```

---

# 19. MVP-Scope

## P0 — Muss in den ersten starken MVP

```text
Arbeitsbereich
Zonen
Tätigkeiten
Personengruppen
Dokumentenupload
Video/Fotoupload
SDB-Erkennung
einfache Dokumentextraktion
Video-Keyframes
Observations
Hazard Candidates
Rückfragen
GBU-Draft als JSON
Maßnahmenplan
Review/Freigabe
PDF-Export
Audit-Historie
Source Snapshot
Quality Report
```

## P1 — Kurz danach

```text
alte GBUs importieren
Delta-Erkennung
Messwerte
Wirksamkeitsprüfung
Versionvergleich
Aufgaben-Zuweisung
Management Summary
DOCX Export
CSV Export
JSON/API Export
Face/Person Blur
bessere Domain Packages
```

## P2 — Später

```text
Live-App-Aufnahme
Grundriss-Zonen-Mapping
Sensor-/IoT-Daten
ERP/EHS-Integrationen
mehrsprachige Exporte
automatische Revalidierung bei Quellenänderung
Enterprise-Freigabeworkflows
branchenbezogene Spezialmodule
```

---

# 20. Entwicklungsplan für den AI-Service

## Phase 0: Architektur und Schemas

Ziel:

```text
Datenmodell finalisieren
JSON Schemas definieren
Job API definieren
Artifact API definieren
Domain Package Format definieren
Quality Gates definieren
```

Deliverables:

```text
API Spec
Schema Spec
Architekturdiagramm
Datenflussdiagramm
Source Snapshot Design
Security-Konzept
```

## Phase 1: Dokumenten-Engine

Ziel:

```text
PDFs verarbeiten
Dokumenttypen erkennen
SDBs extrahieren
Betriebsanweisungen extrahieren
Prüfberichte extrahieren
Extracted Facts erzeugen
Evidence Links speichern
```

Warum zuerst Dokumente?

```text
Dokumente sind strukturierter als Video.
Dokumente liefern schnell hohe fachliche Qualität.
SDBs und Prüfberichte sind für viele GBUs zentral.
```

## Phase 2: Evidence Graph

Ziel:

```text
Claims speichern
Quellen verlinken
Konfidenz speichern
Review-Status speichern
Conflicts speichern
Unknowns speichern
```

Ohne Evidence Graph wird die AI später schwer kontrollierbar.

## Phase 3: Video/Fotopipeline

Ziel:

```text
Video upload verarbeiten
Keyframes extrahieren
Szenen erkennen
Objekte erkennen
OCR auf Frames
Observations erzeugen
Unsicherheiten markieren
```

Noch keine finale GBU direkt aus Video generieren.

## Phase 4: Clarification Engine

Ziel:

```text
fehlende Informationen erkennen
Rückfragen priorisieren
Antworttypen definieren
Antworten mit Hazards verknüpfen
kritische Rückfragen blockieren Finalisierung
```

## Phase 5: Hazard Candidate Engine

Ziel:

```text
Observations + Dokumente + Datenbasis verbinden
Gefährdungskandidaten erzeugen
Konflikte erkennen
Unsicherheiten ausgeben
Fachmodule anwenden
```

## Phase 6: Drafting Engine

Ziel:

```text
strukturierte GBU-Drafts erzeugen
Maßnahmenplan erzeugen
Evidence Report erzeugen
Gap Report erzeugen
Delta Report vorbereiten
```

## Phase 7: Quality Critic und Evaluation

Ziel:

```text
automatische Qualitätsprüfungen
Regression Tests
Gold-Standard-Testfälle
Review Correction Tracking
Critical Miss Analyse
```

## Phase 8: Production Hardening

Ziel:

```text
Monitoring
Kostenkontrolle
Retries
Fallbacks
Security
Mandantentrennung
Logging
Rate Limits
Modellversionierung
Promptversionierung
```

---

# 21. Konkrete Anforderungen an den Entwickler

Der AI-Service-Entwickler sollte auf Basis dieses Briefings eine Architektur vorschlagen mit:

```text
1. technischer Zielarchitektur
2. Komponentenübersicht
3. Datenmodell
4. API-Spezifikation
5. Queue-/Job-Design
6. Storage-Konzept
7. Modellstrategie
8. RAG-/Knowledge-Strategie
9. Domain Package Konzept
10. Evidence Graph Konzept
11. Qualitätsgate-Konzept
12. Datenschutz- und Security-Konzept
13. Evaluationsplan
14. MVP-Roadmap
15. Aufwandsschätzung nach Phasen
```

Wichtigste Architekturentscheidung:

```text
Der AI-Service speichert keine finale Wahrheit.
Er erzeugt Vorschläge, Evidenz, Rückfragen, Bewertungen und Entwürfe.
Das Backend speichert freigegebene Wahrheit, Versionen, Review und Audit.
```

---

# 22. Kurzfassung für den Entwickler

```text
Joseph AI erstellt keine „automatischen GBUs“ als Black Box.

Joseph AI baut eine lebende Arbeitsbereich-Datenbasis auf und erzeugt daraus für konkrete Anlässe evidenzbasierte, prüfbare, versionierte GBU-Entwürfe.

Der AI-Service verarbeitet Videos, Fotos, Dokumente, Messwerte, alte GBUs, Stammdaten und Nutzerantworten.

Er erzeugt Observations, Extracted Facts, Unknowns, Conflicts, Hazard Candidates, Rückfragen, Risk Assessments, Maßnahmenvorschläge, Quality Reports und strukturierte GBU-Drafts.

Jede relevante Aussage braucht Evidenz.
Jede Unsicherheit wird sichtbar gemacht.
Kritische Lücken erzeugen Rückfragen oder Blocker.
Die finale GBU entsteht erst durch menschlichen Review und Freigabe.
```

---

# 23. Qualitätsformel

```text
GBU-Qualität =
gute Arbeitsbereich-Datenbasis
+ aktuelle Erfassung
+ gute Dokumentenextraktion
+ gute Videoanalyse
+ fachliche Domain Packages
+ gezielte Rückfragen
+ Evidenzlinks
+ Qualitätsgates
+ menschlicher Review
+ Versionierung und Audit
```

Der entscheidende Produktstandard lautet:

```text
Nicht schnell irgendeine GBU generieren.
Sondern eine nachvollziehbare, überprüfbare und fachlich belastbare GBU-Version erzeugen.
```

[1]: https://www.bgetem.de/arbeitssicherheit-gesundheitsschutz/themen-von-a-z-1/organisation-von-arbeitssicherheit-und-gesundheitsschutz/gefaehrdungsbeurteilung/durchfuehrung "Die sieben Schritte der Gefährdungsbeurteilung — bgetem.de - BG ETEM"
[2]: https://www.gesetze-im-internet.de/arbschg/__5.html?utm_source=chatgpt.com "§ 5 ArbSchG - Einzelnorm"
[3]: https://www.bfdi.bund.de/DE/Buerger/Inhalte/Arbeit-Besch%C3%A4ftigung/Besch%C3%A4ftigtendatenschutz/FAQ_Besch%C3%A4ftigtendatenschutz.html "BfDI  -  Datenschutzrechte Beschäftigte - FAQ Beschäftigtendatenschutz"
[4]: https://www.baua.de/DE/Themen/Arbeitsgestaltung/Gefaehrdungsbeurteilung/Handbuch-Gefaehrdungsbeurteilung/Grundlagenwissen/Prozessschritte-der-Gefaehrdungsbeurteilung/Prozessschritte-der-Gefaehrdungsbeurteilung_dossier?pos=7 "BAuA  -  Prozessschritte der Gefährdungsbeurteilung - Prozessschritte der Gefährdungsbeurteilung  -  Bundesanstalt für Arbeitsschutz und Arbeitsmedizin"
[5]: https://www.bundesnetzagentur.de/DE/Fachthemen/Digitales/KI/9_Hochrisiko/start.html "Bundesnetzagentur  - 
KI"
[6]: https://www.bfdi.bund.de/DE/Fachthemen/Inhalte/Technik/KI-Verordnung.html "BfDI  -  Technische Anwendungen - Die KI-Verordnung der EU"
