# Data Flow — User Input → Agent → Model → Output

```mermaid
flowchart TB
    subgraph User ["User Input Channels"]
        UI1[Text Message]
        UI2[Voice Audio]
        UI3[Screenshot Image]
        UI4[Document File]
        UI5[Generation Prompt]
    end

    subgraph Gradio ["Gradio UI port 7860"]
        G1[Tab 1: Chat]
        G2[Tab 2: Computer Use]
        G3[Tab 3: Security Research]
        G4[Tab 4: Media Gen]
        G5[Tab 5: Settings]
    end

    subgraph Agents ["Agent Pipeline"]
        A1[Supervisor Agent]
        A2[Intent Classifier]
        A3[Context Analyzer]
        A4[VRAM Monitor]
        A5[Stack Switch Controller]
    end

    subgraph Models ["Model Execution"]
        M1[Ornith-1.5-9B llama-server 8080]
        Q2[Qwen3-14B llama-server 8083]
        M3[UI-TARS-1.5-7B llama-server 8081]
        M4[Security-7B llama-server 8082]
        M5[Flux.1-schnell diffusers]
        M6[Wan2.1-T2V-14B diffusers]
    end

    subgraph Support ["Support Services"]
        K[Kokoro-82M TTS CPU]
        W[Whisper-tiny STT CPU]
        P[pgvector RAG PostgreSQL]
    end

    UI1 --> G1
    UI2 --> G1
    UI3 --> G2
    UI4 --> G1
    UI5 --> G4

    G1 --> A1
    G2 --> A1
    G3 --> A1
    G4 --> A1
    G5 --> A1

    A1 --> M1
    A1 --> Q2
    A1 --> M3
    A1 --> M4
    A1 --> M5
    A1 --> M6

    A2 --> M1
    A2 --> Q2
    A2 --> M3
    A2 --> M4
    A2 --> M5
    A2 --> M6

    A3 --> M1
    A3 --> Q2

    A4 --> M1
    A4 --> Q2
    A4 --> M3
    A4 --> M4
    A4 --> M5
    A4 --> M6

    A5 --> M1
    A5 --> Q2
    A5 --> M3
    A5 --> M4
    A5 --> M5
    A5 --> M6

    M1 --> K
    Q2 --> K
    M4 --> K
    W --> M1
    W --> Q2
    W --> M4

    M1 --> P
    Q2 --> P
    M4 --> P

    M1 --> G1
    Q2 --> G1
    M4 --> G3
    M3 --> G2
    M5 --> G4
    M6 --> G4

    K --> G1
    K --> G3
    W --> G1

    classDef user fill:#e3f2fd,stroke:#0d47a1,stroke-width:2px
    classDef interface fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef model fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef model_gen fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
    classDef model_cpu fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    classDef support fill:#eceff1,stroke:#37474f,stroke-width:2px

    class UI1,UI2,UI3,UI4,UI5 user
    class G1,G2,G3,G4,G5 interface
    class A1,A2,A3,A4,A5 agent
    class M1,Q2,M3,M4 model
    class M5,M6 model_gen
    class K,W model_cpu
    class P support
```
