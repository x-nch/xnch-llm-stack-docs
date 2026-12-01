# RAG Pipeline — Dual BGE+CLIP with Reranking

```mermaid
flowchart TB
    %% Ingestion
    subgraph Ingest ["Ingestion Pipeline"]
        F[Files<br/>PDF, TXT, MD, JPG, MP4]
        C[Chunker<br/>Recursive text splitter]
        TB[Text Embedder<br/>BGE-small-en-v1.5<br/>384-dim]
        IB[Image Embedder<br/>CLIP ViT-B/32<br/>512-dim]
        V[Video Extractor<br/>ffmpeg scene-change<br/>per-frame CLIP]
        PG[(pgvector<br/>PostgreSQL)]
    end

    %% Retrieval
    subgraph Retrieve ["Retrieval Pipeline"]
        Q[User Query<br/>text or image]
        QE[Dual Embed<br/>BGE + CLIP]
        DS[Dual Search<br/>cosine similarity<br/>pgvector HNSW]
        MR[Merge & Rerank<br/>cross-encoder]
        TK[Top-K<br/>5-8 chunks]
    end

    %% Generation
    subgraph Generate ["Generation"]
        CA[Context Assembly<br/>text + images + timestamps]
        LLM[LLM<br/>Ornith / Qwen3-14B / Security]
        R[Response<br/>to user]
    end

    %% Flow
    F --> C
    C --> TB
    C --> IB
    C --> V
    V --> IB
    TB --> PG
    IB --> PG

    Q --> QE
    QE --> TB
    QE --> IB
    TB --> DS
    IB --> DS
    DS --> MR
    MR --> TK
    TK --> CA
    CA --> LLM
    LLM --> R

    classDef ingest fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef retrieve fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef generate fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    classDef db touch:#eceff1,stroke:#37474f,stroke-width:2px

    class F,C,TB,IB,V ingest
    class PG db
    class Q,QE,DS,MR,TK,CA retrieve
    class LLM,R generate
```

---

## Chunk Size Configuration

| Content Type | Chunk Size | Overlap | Embedder |
|--------------|-----------|---------|----------|
| General text | 512 chars | 100 chars | BGE-small |
| Code | 1000 chars | 200 chars | BGE-small |
| PDF documents | 512 chars | 100 chars | BGE-small |
| Video frame captions | 256 chars | 50 chars | CLIP image |

---

## pgvector Query Example

```sql
SELECT content, doc_type, source_path, timestamp_sec,
       1 - (embedding <=> $1) AS similarity
FROM rag_documents
WHERE doc_type = ANY($2)
ORDER BY embedding <=> $1
LIMIT $4;
```
