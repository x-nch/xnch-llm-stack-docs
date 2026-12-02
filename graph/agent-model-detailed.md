# Agent → Model — Detailed Interaction Graph (5 stacks)

```mermaid
flowchart TD
    subgraph SUP_A ["Supervisor"]
        SUP1[Route request]
        SUP2[Session/state]
        SUP3[Approve switch]
    end
    subgraph IC_A ["Intent Classifier"]
        IC1[Classify intent]
    end
    subgraph CA_A ["Context Analyzer"]
        CA1[Token/doc/image budget]
        CA2[KV/offload recommendation]
    end
    subgraph VM_A ["VRAM Monitor"]
        VM1[Poll nvidia-smi/torch peaks]
        VM2[Check 3GB reserve]
    end
    subgraph SWC_A ["Switch Controller"]
        SWC1[Stop/start llama-server]
        SWC2[Load/unload diffusers]
        SWC3[Clear CUDA cache/verify]
    end

    O[Ornith 8080]
    Q[Qwen3-14B 8083]
    U[UI-TARS 8081]
    SE[Security-7B 8082]
    C[Coder-14B 8084]
    F[Flux NF4]
    W[Wan NF4]
    K[Kokoro CPU]
    WH[Whisper CPU]

    SUP1 --> O & Q & U & SE & C & F & W & K & WH
    SUP2 --> O & Q & U & SE & C
    SUP3 --> O & Q & U & SE & C & F & W

    IC1 --> O & Q & U & SE & C & F & W
    CA1 --> O & Q & C
    CA2 --> O & Q & C

    VM1 --> O & Q & U & SE & C & F & W
    VM2 --> O & Q & U & SE & C & F & W

    SWC1 --> O & Q & U & SE & C
    SWC2 --> F & W
    SWC3 --> F & W

    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef model fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef audio fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    class SUP_A,IC_A,CA_A,VM_A,SWC_A,SUP1,SUP2,SUP3,IC1,CA1,CA2,VM1,VM2,SWC1,SWC2,SWC3 agent
    class O,Q,U,SE,C,F,W model
    class K,WH audio
```
