# Data Flow — User Input → Agent → Model → Output

```mermaid
flowchart LR
    %% ============================================
    # USER INPUT CHANNELS
    %% ============================================
    subgraph User ["USER INPUT CHANNELS"]
        UI1[Text Message]
        UI2[Voice Audio]
        UI3[Screenshot Image]
        UI4[Document File]
        UI5[Generation Prompt]
    end

    %% ============================================
    # INTERFACE — GRADIO
    %% ============================================
    subgraph Gradio ["GRADIO INTERFACE (port 7860)"]
        G1[Tab 1: Chat]
        G2[Tab 2: Computer Use]
        G3[Tab 3: Security Research]
        G4[Tab 4: Media Gen]
        G5[Tab 5: Settings]
    end

    %% ============================================
    # AGENT PIPELINE
    %% ============================================
    subgraph Agents ["AGENT PIPELINE"]
        A1[Supervisor Agent<br/>Orchestrator]
        A2[Intent Classifier<br/>Classify request]
        A3[Context Analyzer<br/>Determine context size]
        A4[VRAM Monitor<br/>Check memory]
        A5[Stack Switch<br/>Load/unload models]
    end

    %% ============================================
    # MODEL EXECUTION
    %% ============================================
    subgraph Models ["MODEL EXECUTION"]
        M1[Ornith-1.5-9B<br/>llama-server 8080]
        M2[Qwen3-14B<br/>llama-server 8083]
        M3[UI-TARS-1.5-7B<br/>llama-server 8081]
        M4[Security-7B<br/>llama-server 8082]
        M5[Flux.1-schnell<br/>diffusers]
        M6[Wan2.1-T2V-14B<br/>diffusers]
    end

    %% ============================================
    # AUDIO & RAG SUPPORT
    %% ============================================
    subgraph Support ["SUPPORT SERVICES"]
        K[Kokoro-82M TTS<br/>CPU]
        W[Whisper-tiny STT<br/>CPU]
        P[pgvector RAG<br/>PostgreSQL]
    end

    %% ============================================
    # DATA FLOW — USER → GRADIO
    %% ============================================
    UI1 --> G1
    UI2 --> G1
    UI3 --> G2
    UI4 --> G1
    UI5 --> G4

    %% ============================================
    # DATA FLOW — GRADIO → AGENTS
    %% ============================================
    G1 --> A1
    G2 --> A1
    G3 --> A1
    G4 --> A1
    G5 --> A1

    %% ============================================
    # DATA FLOW — AGENTS → MODELS
    %% ============================================
    A1 -->|Route| M1
    A1 -->|Route| Q2
    A1 -->|Route| U3
    A1 -->|Route| SE4
    A1 -->|Load/unload| F5
    A1 -->|Load/unload| W6

    A2 -->|Intent →| M1
    A2 -->|Intent →| Q2
    A2 -->|Intent →| U3
    A2 -->|Intent →| SE4
    A2 -->|Intent →| F5
    A2 -->|Intent →| W6

    A3 -->|Context →| M1
    A3 -->|Context →| Q2

    A4 -->|VRAM check →| M1
    A4 -->|VRAM check →| Q2
    A4 -->|VRAM check →| U3
    A4 -->|VRAM check →| SE4
    A4 -->|VRAM check →| F5
    A4 -->|VRAM check →| W6

    A5 -->|Load/unload →| M1
    A5 -->|Load/unload →| Q2
    A5 -->|Load/unload →| U3
    A5 -->|Load/unload →| SE4
    A5 -->|Load/unload →| F5
    A5 -->|Load/unload →| W6

    %% ============================================
    # MODEL → AUDIO SUPPORT
    %% ============================================
    M1 -->|TTS text →| K
    M2 -->|TTS text →| K
    M4 -->|TTS text →| K

    M8[Whisper-tiny] -->|Transcribed text →| M1
    M8 -->|Transcribed text →| Q2
    M8 -->|Transcribed text →| SE4

    %% ============================================
    # MODEL → RAG SUPPORT
    %% ============================================
    M1 -->|Store/retrieve →| P
    M2 -->|Store/retrieve →| P
    M4 -->|Store/retrieve →| P

    %% ============================================
    # MODEL → OUTPUT
    %% ============================================
    M1 -->|Text response →| G1
    Q2 -->|Text response →| G1
    SE4 -->|Text response →| G3
    U3 -->|Action JSON →| G2
    F5 -->|Image →| G4
    W6 -->|Video →| G4

    K -->|WAV audio →| G1
    K -->|WAV audio →| G3
    W -->|Transcribed text →| G1

    %% ============================================
    # MODEL ALIASES for clean connections
    %% ============================================
    M1:::model_gpu
    Q2:::model_gpu
    U3:::model_gpu
    SE4:::model_gpu
    F5:::model_gen
    W6:::model_gen
    K:::model_cpu
    W:::model_cpu

    classDef user fill:#e3f2fd,stroke:#0d47a1,stroke-width:2px
    classDef interface fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:3px
    classDef model_gpu fill:#fff3e0,stroke:#e65100,stroke-width:3px
    classDef model_gen fill:#ffe0b2,stroke:#ef6c00,stroke-width:3px
    classDef model_cpu fill:#e8f5e9,stroke:#1b5e20,stroke-width:3px
    classDef support fill:#eceff1,stroke:#37474f,stroke-width:2px

    class UI1,UI2,UI3,UI4,UI5 user
    class G1,G2,G3,G4,G5 interface
    class A1,A2,A3,A4,A5 agent
    class K,W model_cpu
    class P support
```
