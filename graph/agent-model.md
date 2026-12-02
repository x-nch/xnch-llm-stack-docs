# Agent → Model Mapping (5 stacks)

```mermaid
graph LR
    subgraph Agents ["Agents"]
        SUP[Supervisor Agent]
        IC[Intent Classifier]
        CA[Context Analyzer]
        VM[VRAM Monitor]
        SWC[Stack Switch Controller]
    end

    subgraph Models ["Models"]
        O[Ornith-1.5-9B<br/>8080]
        Q[Qwen3-14B<br/>8083]
        U[UI-TARS-1.5-7B<br/>8081]
        SE[Security-7B<br/>8082]
        C[Qwen2.5-Coder-14B<br/>8084]
        F[Flux.1-schnell NF4]
        W[Wan2.1-T2V NF4]
        K[Kokoro-82M CPU]
        WH[Whisper-tiny CPU]
    end

    SUP --> O
    SUP --> Q
    SUP --> U
    SUP --> SE
    SUP --> C
    SUP --> F
    SUP --> W
    SUP --> K
    SUP --> WH

    IC --> O
    IC --> Q
    IC --> U
    IC --> SE
    IC --> C
    IC --> F
    IC --> W

    CA --> O
    CA --> Q
    CA --> C

    VM --> O
    VM --> Q
    VM --> U
    VM --> SE
    VM --> C
    VM --> F
    VM --> W

    SWC --> O
    SWC --> Q
    SWC --> U
    SWC --> SE
    SWC --> C
    SWC --> F
    SWC --> W

    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef model fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef audio fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    class SUP,IC,CA,VM,SWC agent
    class O,Q,U,SE,C,F,W model
    class K,WH audio
```
