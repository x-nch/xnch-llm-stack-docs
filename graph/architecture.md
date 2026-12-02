# Architecture — RTX 3090 LLM Stack (5 stacks)

```mermaid
graph TB
    subgraph Client ["Client Layer"]
        G[Gradio UI port 7860]
        R[REST API]
        C[CLI Agent]
    end

    subgraph Orchestrator ["Orchestration Layer"]
        S[Supervisor Agent]
        IC[Intent Classifier]
        CA[Context Analyzer]
        VM[VRAM Monitor]
        SC[Stack Switch Controller]
    end

    subgraph S1 ["Stack 1: All-in-One (2 users)"]
        O1[Ornith-1.5-9B port 8080 ~5.8 GB]
        U1[UI-TARS-1.5-7B port 8081 ~5.0 GB]
        SE1[Security-7B port 8082 ~4.7 GB]
    end

    subgraph S2 ["Stack 2: Max Security (1 user)"]
        SE2[Security-7B port 8080 ~4.7 GB]
        U2[UI-TARS-1.5-7B port 8081 ~5.0 GB]
        O2[Ornith-1.5-9B port 8082 ~5.8 GB]
    end

    subgraph S3 ["Stack 3: Thinking Only (1 user)"]
        Q3[Qwen3-14B port 8083 ~9.0 GB]
    end

    subgraph S4 ["Stack 4: Media Gen (1 user)"]
        O4[Ornith-1.5-9B resident ~5.8 GB]
        U4[UI-TARS-1.5-7B onload/offload ~5.0 GB]
        F4[Flux.1-schnell NF4 onload/offload ~7.8 GB]
        W4[Wan2.1-T2V-14B NF4 onload/offload ~10.5 GB]
    end

    subgraph S5 ["Stack 5: WebUI Dev (1 user)"]
        C5[Qwen2.5-Coder-14B port 8084 ~12.8 GB]
    end

    subgraph Audio ["CPU Audio all stacks"]
        K[Kokoro-82M TTS ~0.16 GB]
        Wz[Whisper-tiny STT ~0.08 GB]
    end

    subgraph RAG ["RAG Pipeline"]
        PG[pgvector PostgreSQL BGE + CLIP + reranker]
    end

    G --> S
    R --> S
    C --> S

    S --> IC
    S --> CA
    S --> VM
    S --> SC

    IC --> S1
    IC --> S2
    IC --> S3
    IC --> S4
    IC --> S5

    CA --> S1
    CA --> S2
    CA --> S3
    CA --> S5

    VM --> S1
    VM --> S2
    VM --> S3
    VM --> S4
    VM --> S5

    SC --> S1
    SC --> S2
    SC --> S3
    SC --> S4
    SC --> S5

    S1 --> O1
    S1 --> U1
    S1 --> SE1
    S2 --> SE2
    S2 --> U2
    S2 --> O2
    S3 --> Q3
    S4 --> O4
    S4 --> U4
    S4 --> F4
    S4 --> W4
    S5 --> C5

    O1 --> K
    O1 --> Wz
    O1 --> PG
    Q3 --> K
    Q3 --> Wz
    Q3 --> PG
    O4 --> K
    O4 --> Wz
    O4 --> PG
    C5 --> K
    C5 --> Wz
    C5 --> PG

    classDef stack fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    classDef model fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef audio fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    classDef rag fill:#eceff1,stroke:#37474f,stroke-width:2px

    class S1,S2,S3,S4,S5 stack
    class O1,U1,SE1,SE2,U2,O2,Q3,O4,U4,F4,W4,C5 model
    class S,SUP,IC,CA,VM,SC agent
    class K,Wz audio
    class PG rag
```
