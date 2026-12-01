# Agent → Model → Workflow Mapping — Detailed Graphs

```mermaid
flowchart TB
    %% ============================================
    # AGENT LAYER
    %% ============================================
    subgraph Agents ["🤖 AGENT LAYER"]
        direction TB
        SUP[Supervisor Agent<br/>Router + Stack Switcher]
        IC[Intent Classifier Agent<br/>Request Classification]
        CA[Context Analyzer Agent<br/>Context Window Analysis]
        VM[VRAM Monitor Agent<br/>GPU Memory Tracking]
        SC[Stack Switch Controller<br/>Model Load/Unload]
    end

    %% ============================================
    # MODEL LAYER — GPU RESIDENT
    %% ============================================
    subgraph Models_GPU ["🧠 GPU RESIDENT MODELS (llama.cpp)"]
        direction TB
        O[Ornith-1.5-9B Q4_K_M<br/>port 8080<br/>~5.8 GB VRAM<br/>64K GPU → 256K CPU]
        Q[Qwen3-14B Q4_K_M<br/>port 8083<br/>~9.0 GB VRAM<br/>128K native]
        U[UI-TARS-1.5-7B Q4_K_M<br/>port 8081<br/>~5.0 GB VRAM<br/>8K context]
        SE[Qwen2.5-7B-abliterated<br/>port 8082<br/>~4.7 GB VRAM<br/>128K q4_0 KV]
    end

    subgraph Models_Gen ["🎨 GPU GENERATIVE MODELS (diffusers, load/unload)"]
        direction TB
        F[Flux.1-schnell NF4<br/>~7.8 GB VRAM<br/>T5-XXL on CPU]
        W[Wan2.1-T2V-14B NF4<br/>~10.5 GB VRAM<br/>UMT5-XXL on CPU]
    end

    subgraph Models_CPU ["💻 CPU MODELS (always resident)"]
        direction TB
        K[Kokoro-82M<br/>TTS<br/>~0.16 GB RAM]
        W2[Whisper-tiny<br/>STT<br/>~0.08 GB RAM]
    end

    %% ============================================
    # WORKFLOW LAYER
    %% ============================================
    subgraph Workflows ["🔄 WORKFLOW LAYER"]
        direction TB
        W1[W1: Chat + RAG]
        W2[W2: Computer Use]
        W3[W3: Security Research]
        W4[W4: Image Generation]
        W5[W5: Video Generation]
    end

    %% ============================================
    # AGENT → WORKFLOW CONNECTIONS
    %% ============================================
    SUP -->|Routes all requests| W1
    SUP -->|Routes all requests| W2
    SUP -->|Routes all requests| W3
    SUP -->|Routes all requests| W4
    SUP -->|Routes all requests| W5

    IC -->|Classifies intent| W1
    IC -->|Classifies intent| W2
    IC -->|Classifies intent| W3
    IC -->|Classifies intent| W4
    IC -->|Classifies intent| W5

    CA -->|Analyzes context| W1
    CA -->|Analyzes context| W3

    VM -->|Monitors VRAM| W4
    VM -->|Monitors VRAM| W5

    SC -->|Loads/unloads models| W4
    SC -->|Loads/unloads models| W5

    %% ============================================
    # AGENT → MODEL CONNECTIONS
    %% ============================================
    SUP -->|Route chat requests| O
    SUP -->|Route reasoning requests| Q
    SUP -->|Route GUI actions| U
    SUP -->|Route security queries| SE
    SUP -->|Load/unload pipeline| F
    SUP -->|Load/unload pipeline| W
    SUP -->|Route TTS requests| K
    SUP -->|Route STT requests| W2

    IC -->|General chat intent| O
    IC -->|Reasoning intent| Q
    IC -->|Computer use intent| U
    IC -->|Security intent| SE
    IC -->|Image gen intent| F
    IC -->|Video gen intent| W

    CA -->|Context length| O
    CA -->|Context length| Q

    VM -->|Monitor VRAM| O
    VM -->|Monitor VRAM| Q
    VM -->|Monitor VRAM| U
    VM -->|Monitor VRAM| SE
    VM -->|Monitor VRAM| F
    VM -->|Monitor VRAM| W

    SC -->|Start/stop server| O
    SC -->|Start/stop server| Q
    SC -->|Start/stop server| U
    SC -->|Start/stop server| SE
    SC -->|Load/unload pipeline| F
    SC -->|Load/unload pipeline| W

    %% ============================================
    # MODEL → WORKFLOW CONNECTIONS
    %% ============================================
    O -->|Handles chat & RAG| W1
    Q -->|Handles reasoning chat| W1
    U -->|Handles screenshot actions| W2
    SE -->|Handles security analysis| W3
    F -->|Generates images| W4
    W -->|Generates videos| W5

    %% ============================================
    # MODEL → AUDIO CONNECTIONS
    %% ============================================
    O -->|Send text for TTS| K
    Q -->|Send text for TTS| K
    SE -->|Send text for TTS| K
    W2 -->|Transcribe audio input| O
    W2 -->|Transcribe audio input| Q
    W2 -->|Transcribe audio input| SE

    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:3px
    classDef model_gpu fill:#fff3e0,stroke:#e65100,stroke-width:3px
    classDef model_gen fill:#ffe0b2,stroke:#ef6c00,stroke-width:3px
    classDef model_cpu fill:#e8f5e9,stroke:#1b5e20,stroke-width:3px
    classDef workflow fill:#f3e5f5,stroke:#4a148c,stroke-width:3px

    class SUP,IC,CA,VM,SC agent
    class O,Q,U,SE model_gpu
    class F,W model_gen
    class K,W2 model_cpu
    class W1,W2,W3,W4,W5 workflow
```
