**Erkläre mir bei jeder Designentscheidung kurz und klar, warum.**

# compliance-rag

Ein RAG-Assistent, der Fragen zu deutschen Regelwerken (BSI IT-Grundschutz-Kompendium, DSGVO, optional BDSG) beantwortet, jede Aussage mit Quelle belegt und vier Retrieval-Varianten messbar vergleicht.

## Arbeitsweise mit Claude Code
- **Erkläre bei jeder Designentscheidung kurz, warum** (z. B. Chunk-Größe, Modellwahl, Top-k, Schwellenwerte) und welche Alternativen es gab. Ich muss jede Entscheidung selbst begründen können.
- Halte wichtige Entscheidungen im README unter „Designentscheidungen“ fest.
- Arbeite die Schritte unten der Reihe nach ab. Nach jedem Schritt: kurz zusammenfassen, was gebaut wurde, und einen sinnvollen Commit vorschlagen.
- Keine Secrets ins Repo: API-Schlüssel nur in `.env` (ist in `.gitignore`), Platzhalter in `.env.example`.
- Die Quelldokumente nicht ins Repo kopieren, sondern per Skript von der offiziellen Quelle laden (Ordner `data/`, nicht versioniert). Nutzungsbedingungen der Quellen kurz prüfen.

## Warum dieses Thema
- **Zeigt den Nutzen von Hybrid Search:** Begriffe wie „OPS.1.1.3“, „Art. 32 DSGVO“ oder Fachabkürzungen findet reine Vektorsuche oft schlecht, Stichwortsuche (BM25) dagegen gut. Umgekehrt findet Vektorsuche Umschreibungen („Wie sichere ich Passwörter?“).
- Deutsche Texte: Multilingualität ist ein echtes Thema (Embedding-Modell, Tokenisierung, Stemming).
- Antworten müssen **mit Quelle belegt** sein, also Groundedness und Zitate.

## Architektur
1. **Ingestion:** PDF/HTML einlesen → Struktur erhalten (Bausteine, Artikel, Absätze) → **Chunking entlang der Struktur** statt fester Zeichenzahl. Metadaten pro Chunk: Quelle, Kapitel/Artikel, Seite.
2. **Index in Postgres:**
   - **pgvector** für Embeddings (Vektorsuche)
   - **Postgres-Volltextsuche** (`tsvector`, deutsche Konfiguration) für die Stichwortsuche
3. **Retrieval:** Vektor- und Stichwortsuche parallel, Zusammenführen mit **Reciprocal Rank Fusion (RRF)**.
4. **Reranking:** Top-20 bis Top-50 mit einem **Cross-Encoder** neu sortieren (multilinguales Reranker-Modell lokal oder per API).
5. **Generierung:** Das LLM antwortet nur aus den gefundenen Chunks, **mit Quellenangabe pro Aussage**; wenn nichts passt: „Dazu finde ich in den Dokumenten nichts.“
6. **Schnittstelle:** CLI und FastAPI-Endpunkt, optional eine kleine Oberfläche. Optional: **MCP-Server**, damit ein Agent die Suche als Tool nutzen kann (agentic RAG).

Stack: Python 3.14 mit uv, FastAPI, Postgres + pgvector in Docker (`docker compose up`), multilinguales Embedding-Modell (lokal über Hugging Face oder per API), LLM per API.

## Evaluation (der wichtigste Teil)
- **Testset mit ca. 50 Fragen**, jeweils mit der richtigen Quelle (Chunk/Artikel). Mischung: exakte Begriffe, Umschreibungen, Fragen über mehrere Stellen, Fragen ohne Antwort in den Dokumenten. Teils von Hand, teils LLM-generiert und von Hand geprüft.
- **Retrieval-Metriken:** Recall@5, Recall@10, MRR.
- **Antwort-Metriken:** Groundedness/Faithfulness, Antwortrelevanz, korrektes „weiß ich nicht“. Mit LLM-as-a-Judge (eigene Prompts oder ein Framework wie Ragas); Stichproben von Hand prüfen.
- **Vergleich von vier Varianten:** nur BM25 · nur Vektor · Hybrid (RRF) · Hybrid + Reranking. Ergebnis als Tabelle im README, dazu Latenz und Kosten pro Anfrage.
- Optional: Chunk-Größen vergleichen; Reranker bei verschiedenen Top-k.

## Schritte
| Schritt | Inhalt | Ergebnis |
|---|---|---|
| 1 | Docker-Setup, Dokumente laden, Chunking | Chunks mit Metadaten in Postgres |
| 2 | Embeddings + Vektorsuche, Volltextsuche, RRF | Hybrid-Suche per CLI |
| 3 | Reranker, Generierung mit Zitaten | Funktionierender Assistent |
| 4 | Testset + Evaluations-Skript | Tabelle mit vier Varianten |
| 5 | README: Architektur, Entscheidungen, Ergebnisse, Grenzen | Repo fertig |
| optional | MCP-Server; Variante mit Azure AI Search | Agentic RAG; Azure-Vergleich |

## Fragen, die ich am Ende beantworten können will
- Warum Chunking entlang der Struktur? Was passiert bei zu großen oder zu kleinen Chunks?
- Unterschied Bi-Encoder (Embedding) vs. Cross-Encoder (Reranker), und warum nicht alles mit dem Cross-Encoder?
- Warum Hybrid Search? Wann gewinnt BM25, wann die Vektorsuche? Wie funktioniert RRF?
- Precision vs. Recall: Warum beim Retrieval eher auf Recall und beim Reranking auf Precision optimieren?
- Wie misst man Groundedness, und wo ist LLM-as-a-Judge unzuverlässig?
- Wie skaliert das bei 100.000 Dokumenten (Index, Kosten, Latenz, Caching)?
- Berechtigungen: Wie sieht ein Nutzer nur Chunks, die er sehen darf (Metadaten-Filter)?
- RAG vs. Agent mit direktem Dateizugriff: Wann ist was besser? Mit eigenen Messwerten belegen.
