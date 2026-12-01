# Agent → Workflow → Model — Detailed Flow Graph

```mermaid
flowchart TB
    %% ============================================
    # USER INPUT LAYER
    %% ============================================
    subgraph User_Input ["USER INPUT"]
        UI1[Text message]
        UI2[Voice audio]
        UI3[Screenshot image]
        UI4[Document upload]
        UI5[Generation prompt]
    end

    %% ============================================
    # INTERFACE LAYER — GRADIO
    %% ============================================
    subgraph Gradio ["GRADIO UI (port 7860)"]
        G1[Tab 1: Chat]
        G2[Tab 2: Computer Use]
        G3[Tab 3: Security Research]
        G4[Tab 4: Media Gen]
        G5[Tab 5: Settings]
    end

    %% ============================================
    # AGENT LAYER
    %% ============================================
    subgraph Agents ["AGENT LAYER"]
        A1[Supervisor Agent]
        A2[Intent Classifier]
        A3[Context Analyzer]
        A4[VRAM Monitor]
        A5[Stack Switch Controller]
    end

    %% ============================================
    # WORKFLOW LAYER
    %% ============================================
    subgraph Workflows ["WORKFLOW LAYER"]
        WF1[W1: Chat + RAG]
        WF2[W2: Computer Use]
        WF3[W3: Security Research]
        WF4[W4: Image Generation]
        WF5[W5: Video Generation]
    end

    %% ============================================
    # MODEL LAYER
    %% ============================================
    subgraph Models ["MODEL LAYER"]
        M1[Ornith-1.5-9B<br/>port 8080]
        M2[Qwen3-14B<br/>port 8083]
        M3[UI-TARS-1.5-7B<br/>port 8081]
        M4[Security-7B<br/>port 8082]
        M5[Flux.1-schnell NF4]
        M6[Wan2.1-T2V-14B NF4]
        M7[Kokoro-82M TTS CPU]
        M8[Whisper-tiny STT CPU]
    end

    %% ============================================
    # USER → GRADIO
    %% ============================================
    UI1 --> G1
    UI2 --> G1
    UI3 --> G2
    UI4 --> G1
    UI5 --> G4

    %% ============================================
    # GRADIO → AGENTS
    %% ============================================
    G1 --> A1
    G2 --> A1
    G3 --> A1
    G4 --> A1
    G5 --> A1

    %% ============================================
    # AGENT → WORKFLOW MAPPING
    %% ============================================
    A1 --> WF1
    A1 --> WF2
    A1 --> WF3
    A1 --> WF4
    A1 --> WF5

    A2 -->|Classifies| WF1
    A2 -->|Classifies| WF2
    A2 -->|Classifies| WF3
    A2 -->|Classifies| WF4
    A2 -->|Classifies| WF5

    A3 -->|Analyzes context| WF1
    A3 -->|Analyzes context| WF3

    A4 -->|Monitors VRAM| WF4
    A4 -->|Monitors VRAM| WF5

    A5 -->|Loads/unloads| WF4
    A5 -->|Loads/unloads| WF5

    %% ============================================
    # WORKFLOW → MODEL MAPPING
    %% ============================================
    WF1 -->|Primary| M1
    WF1 -->|Alternative| M2
    WF1 -->|Audio output| M7
    WF1 -->|Audio input| M8

    WF2 -->|Primary| M3

    WF3 -->|Primary| M4

    WF4 -->|Primary| M5

    WF5 -->|Primary| M6

    %% ============================================
    # MODEL → AUDIO CROSS-CONNECTIONS
    %% ============================================
    M1 -->|TTS request| M7
    M2 -->|TTS request| M7
    M4 -->|TTS request| M7
    M8 -->|Transcribed text| M1
    M8 -->|Transcribed text| M2
    M8 -->|Transcribed text| M4

    %% ============================================
    # STYLING
    %% ============================================
    classDef input fill:#e3f2fd,stroke:#0d47a1,stroke-width:2px
    classDef interface fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:3px
    classDef workflow fill:#fce4ec,stroke:#880e4f,stroke-width:3px
    classDef model fill:#fff3e0,stroke:#e65100,stroke-width:3px
    classDef audio fill:#e0f2f1,stroke:#00695c,stroke-width:2px

    class UI1,UI2,UI3,UI4,UI5 input
    class G1,G2,G3,G4,G5 interface
    class A1,A2,A3,A4,A5 agent
    class WF1,WF2,WF3,WF4,WF5 workflow
    class M1,M2,M3,M4,M5,M6 model
    class M7,M8 audio
```
