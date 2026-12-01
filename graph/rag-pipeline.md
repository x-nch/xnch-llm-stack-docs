# RAG Pipeline — Dual BGE+CLIP with Reranking

```mermaid
flowchart TB
    subgraph Ingest ["Ingestion Pipeline"]
        F[Files: PDF, TXT, MD, JPG, MP4]
        C[Chunker: Recursive text splitter]
        TB[Text Embedder: BGE-small-en-v1.5 384-dim]
        IB[Image Embedder: CLIP ViT-B/32 512-dim]
        V[Video Extractor: ffmpeg scene-change per-frame CLIP]
        PG[(pgvector PostgreSQL)]
    end

    subgraph Retrieve ["Retrieval Pipeline"]
        Q[User Query: text or image]
        QE[Dual Embed: BGE + CLIP]
        DS[Dual Search: cosine similarity pgvector HNSW]
        MR[Merge & Rerank: cross-encoder]
        TK[Top-K: 5-8 chunks]
    end

    subgraph Generate ["Generation"]
        CA[Context Assembly: text + images + timestamps]
        LLM[LLM: Ornith / Qwen3-14B / Security]
        R[Response to user]
    end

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
    classDef db fill:#eceff1,stroke:#37474f,stroke-width:2px

    class F,C,TB,IB,V ingest
    class PG db
    class Q,QE,DS,MR,TK,CA retrieve
    class LLM,R generate
```
