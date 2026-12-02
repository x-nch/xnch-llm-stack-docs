# Stack → Model → Agent Mapping (5 stacks)

```mermaid
flowchart TD
    SUP[Supervisor/Router/Switch/VRAM/Intent/Context Agents]

    subgraph S1 ["Stack 1: All-in-One (2 users)"]
        S1_O[Ornith-1.5-9B]
        S1_U[UI-TARS-1.5-7B]
        S1_SE[Security-7B]
        S1_A[Kokoro/Whisper CPU]
    end

    subgraph S2 ["Stack 2: Max Security (1 user)"]
        S2_SE[Security-7B 128K]
        S2_U[UI-TARS-1.5-7B]
        S2_O[Ornith-1.5-9B]
        S2_A[Kokoro/Whisper CPU]
    end

    subgraph S3 ["Stack 3: Thinking Only (1 user)"]
        S3_Q[Qwen3-14B]
        S3_A[Kokoro/Whisper CPU]
    end

    subgraph S4 ["Stack 4: Media Gen (1 user)"]
        S4_O[Ornith-1.5-9B resident]
        S4_U[UI-TARS-1.5-7B onload]
        S4_F[Flux NF4 onload]
        S4_W[Wan2.1 NF4 onload]
        S4_A[Kokoro/Whisper CPU]
    end

    subgraph S5 ["Stack 5: WebUI Dev (1 user)"]
        S5_C[Qwen2.5-Coder-14B]
        S5_A[Kokoro/Whisper CPU]
    end

    SUP --> S1
    SUP --> S2
    SUP --> S3
    SUP --> S4
    SUP --> S5

    S1 --> S1_O
    S1 --> S1_U
    S1 --> S1_SE
    S1 --> S1_A
    S2 --> S2_SE
    S2 --> S2_U
    S2 --> S2_O
    S2 --> S2_A
    S3 --> S3_Q
    S3 --> S3_A
    S4 --> S4_O
    S4 --> S4_U
    S4 --> S4_F
    S4 --> S4_W
    S4 --> S4_A
    S5 --> S5_C
    S5 --> S5_A

    classDef stack fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    classDef model fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    class S1,S2,S3,S4,S5 stack
    class S1_O,S1_U,S1_SE,S2_SE,S2_U,S2_O,S3_Q,S4_O,S4_U,S4_F,S4_W,S5_C,S1_A,S2_A,S3_A,S4_A,S5_A model
    class SUP agent
```
