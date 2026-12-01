# Stack → Model → Agent — Complete Mapping Graph

```mermaid
graph TB
    %% ============================================
    # STACK 1 — All-in-One (2 users concurrent)
    %% ============================================
    subgraph S1 ["Stack 1: All-in-One (2 users)"]
        direction TB
        S1_O[Ornith-1.5-9B Q4_K_M]
        S1_U[UI-TARS-1.5-7B Q4_K_M]
        S1_SE[Security-7B Q4_K_M]
        S1_K[Kokoro-82M TTS]
        S1_W[Whisper-tiny STT]
    end

    subgraph S1_Agents ["Stack 1 Agents"]
        S1_SUP[Supervisor]
        S1_IC[Intent Classifier]
        S1_CA[Context Analyzer]
        S1_VM[VRAM Monitor]
        S1_SWC[Switch Controller]
    end

    %% ============================================
    # STACK 2 — Max Security (1 user)
    %% ============================================
    subgraph S2 ["Stack 2: Max Security (1 user)"]
        direction TB
        S2_SE[Security-7B Q4_K_M]
        S2_U[UI-TARS-1.5-7B Q4_K_M]
        S2_O[Ornith-1.5-9B Q4_K_M]
        S2_K[Kokoro-82M TTS]
        S2_W[Whisper-tiny STT]
    end

    subgraph S2_Agents ["Stack 2 Agents"]
        S2_SUP[Supervisor]
        S2_IC[Intent Classifier]
        S2_CA[Context Analyzer]
        S2_VM[VRAM Monitor]
        S2_SWC[Switch Controller]
    end

    %% ============================================
    # STACK 3 — Thinking Only (1 user)
    %% ============================================
    subgraph S3 ["Stack 3: Thinking Only (1 user)"]
        direction TB
        S3_Q[Qwen3-14B Q4_K_M]
        S3_K[Kokoro-82M TTS]
        S3_W[Whisper-tiny STT]
    end

    subgraph S3_Agents ["Stack 3 Agents"]
        S3_SUP[Supervisor]
        S3_IC[Intent Classifier]
        S3_CA[Context Analyzer]
        S3_VM[VRAM Monitor]
        S3_SWC[Switch Controller]
    end

    %% ============================================
    # STACK 4 — Media Gen (1 user)
    %% ============================================
    subgraph S4 ["Stack 4: Media Gen (1 user)"]
        direction TB
        S4_O[Ornith-1.5-9B Q4_K_M]
        S4_U[UI-TARS-1.5-7B Q4_K_M]
        S4_F[Flux.1-schnell NF4]
        S4_W[Wan2.1-T2V-14B NF4]
        S4_K[Kokoro-82M TTS]
        S4_W2[Whisper-tiny STT]
    end

    subgraph S4_Agents ["Stack 4 Agents"]
        S4_SUP[Supervisor]
        S4_IC[Intent Classifier]
        S4_CA[Context Analyzer]
        S4_VM[VRAM Monitor]
        S4_SWC[Switch Controller]
    end

    %% ============================================
    # Stack → Model Edges
    %% ============================================
    S1 --> S1_O
    S1 --> S1_U
    S1 --> S1_SE
    S1 --> S1_K
    S1 --> S1_W

    S2 --> S2_SE
    S2 --> S2_U
    S2 --> S2_O
    S2 --> S2_K
    S2 --> S2_W

    S3 --> S3_Q
    S3 --> S3_K
    S3 --> S3_W

    S4 --> S4_O
    S4 --> S4_U
    S4 --> S4_F
    S4 --> S4_W
    S4 --> S4_K
    S4 --> S4_W2

    %% ============================================
    # Model → Agent Edges (Stack 1)
    %% ============================================
    S1_O --> S1_SUP
    S1_U --> S1_SUP
    S1_SE --> S1_SUP
    S1_K --> S1_SUP
    S1_W --> S1_SUP

    S1_O --> S1_IC
    S1_U --> S1_IC
    S1_SE --> S1_IC

    S1_O --> S1_CA
    S1_SE --> S1_CA

    S1_O --> S1_VM
    S1_U --> S1_VM
    S1_SE --> S1_VM

    S1_O --> S1_SWC
    S1_U --> S1_SWC
    S1_SE --> S1_SWC

    %% ============================================
    # Model → Agent Edges (Stack 2)
    %% ============================================
    S2_SE --> S2_SUP
    S2_U --> S2_SUP
    S2_O --> S2_SUP
    S2_K --> S2_SUP
    S2_W --> S2_SUP

    S2_SE --> S2_IC
    S2_U --> S2_IC
    S2_O --> S2_IC

    S2_SE --> S2_CA
    S2_O --> S2_CA

    S2_SE --> S2_VM
    S2_U --> S2_VM
    S2_O --> S2_VM

    S2_SE --> S2_SWC
    S2_U --> S2_SWC
    S2_O --> S2_SWC

    %% ============================================
    # Model → Agent Edges (Stack 3)
    %% ============================================
    S3_Q --> S3_SUP
    S3_K --> S3_SUP
    S3_W --> S3_SUP

    S3_Q --> S3_IC
    S3_K --> S3_IC
    S3_W --> S3_IC

    S3_Q --> S3_CA
    S3_K --> S3_CA
    S3_W --> S3_CA

    S3_Q --> S3_VM
    S3_K --> S3_VM
    S3_W --> S3_VM

    S3_Q --> S3_SWC
    S3_K --> S3_SWC
    S3_W --> S3_SWC

    %% ============================================
    # Model → Agent Edges (Stack 4)
    %% ============================================
    S4_O --> S4_SUP
    S4_U --> S4_SUP
    S4_F --> S4_SUP
    S4_W --> S4_SUP
    S4_K --> S4_SUP
    S4_W2 --> S4_SUP

    S4_O --> S4_IC
    S4_U --> S4_IC
    S4_F --> S4_IC
    S4_W --> S4_IC

    S4_O --> S4_CA
    S4_U --> S4_CA
    S4_F --> S4_CA
    S4_W --> S4_CA

    S4_O --> S4_VM
    S4_U --> S4_VM
    S4_F --> S4_VM
    S4_W --> S4_VM

    S4_O --> S4_SWC
    S4_U --> S4_SWC
    S4_F --> S4_SWC
    S4_W --> S4_SWC

    %% ============================================
    # Stack → Workflow Mapping
    %% ============================================
    S1 -->|W1: Chat + RAG| S1_O
    S1 -->|W2: Computer Use| S1_U
    S1 -->|W3: Security Research| S1_SE
    S2 -->|W3: Security Research| S2_SE
    S2 -->|W2: Computer Use| S2_U
    S2 -->|W1: Chat| S2_O
    S3 -->|W1: Reasoning Chat| S3_Q
    S4 -->|W1: Chat| S4_O
    S4 -->|W2: Computer Use| S4_U
    S4 -->|W4: Image Gen| S4_F
    S4 -->|W5: Video Gen| S4_W

    %% ============================================
    # Styling
    %% ============================================
    classDef stack fill:#f1f8e9,stroke:#33691e,stroke-width:3px
    classDef model fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef audio fill:#fce4ec,stroke:#880e4f,stroke-width:2px

    class S1,S2,S3,S4 stack
    class S1_O,S1_U,S1_SE,S2_SE,S2_U,S2_O,S3_Q,S4_O,S4_U,S4_F,S4_W model
    class S1_K,S1_W,S2_K,S2_W,S3_K,S3_W,S4_K,S4_W2 audio
    class S1_SUP,S1_IC,S1_CA,S1_VM,S1_SWC agent
    class S2_SUP,S2_IC,S2_CA,S2_VM,S2_SWC agent
    class S3_SUP,S3_IC,S3_CA,S3_VM,S3_SWC agent
    class S4_SUP,S4_IC,S4_CA,S4_VM,S4_SWC agent
```
