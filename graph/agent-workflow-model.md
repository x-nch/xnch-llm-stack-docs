# Agent → Workflow → Model — Detailed Flow Graph (5 stacks)

```mermaid
flowchart TB
    subgraph User_Input ["USER INPUT"]
        UI1[Text]
        UI2[Voice]
        UI3[Screenshot]
        UI4[Files]
        UI5[Media prompt]
        UI6[WebUI/code prompt]
    end

    subgraph Gradio ["GRADIO UI 6 tabs"]
        G1[Chat]
        G2[Computer Use]
        G3[Security]
        G4[Media Gen]
        G5[WebUI Dev]
        G6[Settings]
    end

    subgraph Agents ["AGENTS"]
        A1[Supervisor]
        A2[Intent Classifier]
        A3[Context Analyzer]
        A4[VRAM Monitor]
        A5[Switch Controller]
    end

    subgraph Workflows ["WORKFLOWS"]
        WF1[W1 Chat+RAG]
        WF2[W2 Computer Use]
        WF3[W3 Security]
        WF4[W4 Image Gen]
        WF5[W5 Video Gen]
        WF6[W6 WebUI Dev]
    end

    subgraph Models ["MODELS"]
        M1[Ornith 8080]
        M2[Qwen3-14B 8083]
        M3[UI-TARS 8081]
        M4[Security-7B 8082]
        M5[Coder-14B 8084]
        M6[Flux NF4]
        M7[Wan NF4]
        M8[Kokoro CPU]
        M9[Whisper CPU]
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

    A1 --> WF1 & WF2 & WF3 & WF4 & WF5 & WF6
    A2 --> WF1 & WF2 & WF3 & WF4 & WF5 & WF6
    A3 --> WF1 & WF3 & WF6
    A4 --> WF2 & WF4 & WF5 & WF6
    A5 --> WF2 & WF4 & WF5 & WF6

    WF1 --> M1
    WF1 --> M2
    WF1 --> M8
    WF1 --> M9
    WF2 --> M3
    WF3 --> M4
    WF3 --> M8
    WF4 --> M6
    WF5 --> M7
    WF6 --> M5
    WF6 --> M8
    WF6 --> M9
```
