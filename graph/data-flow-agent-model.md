# Data Flow — User Input → Agent → Model → Output (5 stacks)

```mermaid
flowchart TB
    subgraph User ["User Input"]
        UI1[Text]
        UI2[Voice]
        UI3[Screenshot]
        UI4[Files]
        UI5[Image/Video Prompt]
        UI6[WebUI/Code Prompt]
    end

    subgraph UI ["Gradio 6 Tabs"]
        G1[Chat]
        G2[Computer Use]
        G3[Security]
        G4[Media Gen]
        G5[WebUI Dev]
        G6[Settings]
    end

    subgraph Agents ["Agents"]
        A1[Supervisor]
        A2[Intent]
        A3[Context]
        A4[VRAM]
        A5[Switch]
    end

    subgraph Models ["Models"]
        M1[Ornith 8080]
        M2[Qwen3-14B 8083]
        M3[UI-TARS 8081]
        M4[Security-7B 8082]
        M5[Coder-14B 8084]
        M6[Flux NF4]
        M7[Wan NF4]
    end

    subgraph Support ["Support"]
        K[Kokoro TTS CPU]
        WH[Whisper STT CPU]
        P[pgvector RAG]
    end

    UI1 --> G1
    UI2 --> G1
    UI3 --> G2
    UI4 --> G1
    UI4 --> G3
    UI4 --> G5
    UI5 --> G4
    UI6 --> G5

    G1 --> A1
    G2 --> A1
    G3 --> A1
    G4 --> A1
    G5 --> A1
    G6 --> A1

    A1 --> A2 --> A3 --> A4 --> A5
    A5 --> M1
    A5 --> M2
    A5 --> M3
    A5 --> M4
    A5 --> M5
    A5 --> M6
    A5 --> M7

    WH --> M1
    WH --> M2
    WH --> M4
    WH --> M5
    M1 --> P
    M2 --> P
    M4 --> P
    M5 --> P

    M1 --> G1
    M2 --> G1
    M3 --> G2
    M4 --> G3
    M5 --> G5
    M6 --> G4
    M7 --> G4
    M1 --> K --> G1
    M4 --> K --> G3
    M5 --> K --> G5
```
