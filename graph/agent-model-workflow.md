# Agent → Model → Workflow Mapping

```mermaid
flowchart TD
    subgraph Agents ["Agent Layer"]
        SUP[Supervisor Agent]
        IC[Intent Classifier]
        CA[Context Analyzer]
        VM[VRAM Monitor]
        SWC[Stack Switch Controller]
    end

    subgraph GPU_Models ["GPU Resident Models"]
        O[Ornith-1.5-9B Q4_K_M]
        Q[Qwen3-14B Q4_K_M]
        U[UI-TARS-1.5-7B Q4_K_M]
        SE[Security-7B Q4_K_M]
        F[Flux.1-schnell NF4]
        W[Wan2.1-T2V-14B NF4]
    end

    subgraph CPU_Models ["CPU Models"]
        K[Kokoro-82M TTS]
        W2[Whisper-tiny STT]
    end

    subgraph Workflows ["Workflow Layer"]
        W1[W1: Chat + RAG]
        W2[W2: Computer Use]
        W3[W3: Security Research]
        W4[W4: Image Generation]
        W5[W5: Video Generation]
    end

    SUP --> W1
    SUP --> W2
    SUP --> W3
    SUP --> W4
    SUP --> W5

    IC --> W1
    IC --> W2
    IC --> W3
    IC --> W4
    IC --> W5

    CA --> W1
    CA --> W3

    VM --> W4
    VM --> W5

    SWC --> W4
    SWC --> W5

    SUP --> O
    SUP --> Q
    SUP --> U
    SUP --> SE
    SUP --> F
    SUP --> W

    IC --> O
    IC --> Q
    IC --> U
    IC --> SE
    IC --> F
    IC --> W

    CA --> O
    CA --> Q

    VM --> O
    VM --> Q
    VM --> U
    VM --> SE
    VM --> F
    VM --> W

    SWC --> O
    SWC --> Q
    SWC --> U
    SWC --> SE
    SWC --> F
    SWC --> W

    O --> W1
    Q --> W1
    U --> W2
    SE --> W3
    F --> W4
    W --> W5

    O --> K
    Q --> K
    SE --> K
    W2 --> O
    W2 --> Q
    W2 --> SE

    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef model fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef model_gen fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
    classDef audio fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    classDef workflow fill:#f3e5f5,stroke:#4a148c,stroke-width:2px

    class SUP,IC,CA,VM,SWC agent
    class O,Q,U,SE model
    class F,W model_gen
    class K,W2 audio
    class W1,W2,W3,W4,W5 workflow
```
