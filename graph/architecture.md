# System Architecture — RTX 3090 LLM Stack

```mermaid
graph TB
    %% Client Layer
    subgraph Client ["Client Layer"]
        G[Gradio UI<br/>port 7860<br/>localhost only]
        R[REST API]
        C[CLI Agent]
    end

    %% Orchestration Layer
    subgraph Orchestrator ["Orchestration Layer"]
        S[Supervisor Agent<br/>Router + Switcher]
        IC[Intent Classifier]
        CA[Context Analyzer]
        VM[VRAM Monitor]
        SC[Stack Switch Controller]
    end

    %% Stacks
    subgraph S1 ["Stack 1 — All-in-One (2 users)"]
        O1[Ornith-1.5-9B<br/>port 8080<br/>~5.8 GB]
        U1[UI-TARS-1.5-7B<br/>port 8081<br/>~5.0 GB]
        SE1[Security-7B<br/>port 8082<br/>~4.7 GB]
    end

    subgraph S2 ["Stack 2 — Max Security (1 user)"]
        SE2[Security-7B<br/>port 8080<br/>128K context<br/>~4.7 GB]
        U2[UI-TARS-1.5-7B<br/>port 8081<br/>~5.0 GB]
        O2[Ornith-1.5-9B<br/>port 8082<br/>~5.8 GB]
    end

    subgraph S3 ["Stack 3 — Thinking Only (1 user)"]
        Q3[Qwen3-14B<br/>port 8080<br/>128K context<br/>~9.0 GB]
    end

    subgraph S4 ["Stack 4 — Media Gen (1 user)"]
        O4[Ornith-1.5-9B<br/>resident<br/>~5.8 GB]
        U4[UI-TARS-1.5-7B<br/>onload/offload<br/>~5.0 GB]
        F4[Flux.1-schnell<br/>NF4 load/unload<br/>~7.8 GB]
        W4[Wan2.1-T2V-14B<br/>NF4 load/unload<br/>~10.5 GB]
    end

    %% CPU Audio
    subgraph Audio ["CPU Audio (all stacks)"]
        K[Kokoro-82M<br/>TTS<br/>~0.16 GB RAM]
        W[Whisper-tiny<br/>STT<br/>~0.08 GB RAM]
    end

    %% RAG
    subgraph RAG ["RAG Pipeline"]
        PG[pgvector<br/>PostgreSQL<br/>BGE + CLIP embeddings]
    end

    %% Connections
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

    CA --> S1
    CA --> S2
    CA --> S3
    CA --> S4

    VM --> S1
    VM --> S2
    VM --> S3
    VM --> S4

    SC --> S1
    SC --> S2
    SC --> S3
    SC --> S4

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

    O1 --> K
    O1 --> W
    O1 --> PG

    Q3 --> K
    Q3 --> W
    Q3 --> PG

    O4 --> K
    O4 --> W
    O4 --> PG

    classDef stack1 fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef stack2 fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef stack3 fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef stack4 fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    classDef audio fill:#ffebee,stroke:#b71c1c,stroke-width:2px
    classDef rag fill:#eceff1,stroke:#37474f,stroke-width:2px

    class O1,U1,SE1 stack1
    class SE2,U2,O2 stack2
    class Q3 stack3
    class O4,U4,F4,W4 stack4
    class K,W audio
    class PG rag
```

---

## Stack VRAM Comparison

```mermaid
bar
    title VRAM Usage per Stack (GB)
    x-axis Stack
    y-axis VRAM GB
    "Stack 1: All-in-One" : 18.3
    "Stack 2: Max Security" : 19.0
    "Stack 3: Thinking Only" : 12.6
    "Stack 4: Media Gen" : 14.1
```
