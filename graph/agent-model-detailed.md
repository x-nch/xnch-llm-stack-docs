# Agent → Model — Detailed Interaction Graph

```mermaid
flowchart TD
    subgraph SUP_SUP ["Supervisor Agent"]
        SUP1[Route user request]
        SUP2[Monitor stack health]
        SUP3[Approve stack switch]
        SUP4[Track session state]
    end

    subgraph IC_IC ["Intent Classifier"]
        IC1[Analyze user input]
        IC2[Extract keywords]
        IC3[Semantic similarity]
    end

    subgraph CA_CA ["Context Analyzer"]
        CA1[Count conversation tokens]
        CA2[Count RAG chunks]
        CA3[Count image frames]
    end

    subgraph VM_VM ["VRAM Monitor"]
        VM1[Read nvidia-smi]
        VM2[Track per-model allocation]
        VM3[Calculate free VRAM]
    end

    subgraph SWC_SWC ["Stack Switch Controller"]
        SWC1[Send shutdown signal]
        SWC2[Wait for termination]
        SWC3[Clear CUDA cache]
        SWC4[Start llama-server]
        SWC5[Load diffusers pipeline]
    end

    O[Ornith-1.5-9B port 8080]
    Q[Qwen3-14B port 8083]
    U[UI-TARS-1.5-7B port 8081]
    SE[Security-7B port 8082]
    F[Flux.1-schnell NF4]
    W[Wan2.1-T2V-14B NF4]
    K[Kokoro-82M TTS CPU]
    W2[Whisper-tiny STT CPU]

    SUP1 --> O
    SUP1 --> Q
    SUP1 --> U
    SUP1 --> SE
    SUP1 --> F
    SUP1 --> W
    SUP1 --> K
    SUP1 --> W2

    SUP2 --> O
    SUP2 --> Q
    SUP2 --> U
    SUP2 --> SE
    SUP2 --> F
    SUP2 --> W

    SUP3 --> O
    SUP3 --> Q
    SUP3 --> U
    SUP3 --> SE
    SUP3 --> F
    SUP3 --> W

    SUP4 --> O
    SUP4 --> Q
    SUP4 --> U
    SUP4 --> SE

    IC1 --> O
    IC1 --> Q
    IC1 --> U
    IC1 --> SE
    IC1 --> F
    IC1 --> W

    CA1 --> O
    CA1 --> Q

    VM1 --> O
    VM1 --> Q
    VM1 --> U
    VM1 --> SE
    VM1 --> F
    VM1 --> W

    SWC1 --> O
    SWC1 --> Q
    SWC1 --> U
    SWC1 --> SE
    SWC4 --> O
    SWC4 --> Q
    SWC4 --> U
    SWC4 --> SE
    SWC5 --> F
    SWC5 --> W

    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef model fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef model_gen fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
    classDef audio fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px

    class SUP_SUP,SUP1,SUP2,SUP3,SUP4 agent
    class IC_IC,IC1,IC2,IC3 agent
    class CA_CA,CA1,CA2,CA3 agent
    class VM_VM,VM1,VM2,VM3 agent
    class SWC_SWC,SWC1,SWC2,SWC3,SWC4,SWC5 agent
    class O,Q,U,SE model
    class F,W model_gen
    class K,W2 audio
```
