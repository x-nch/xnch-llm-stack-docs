# Agent → Model — Detailed Interaction Graph

```mermaid
flowchart LR
    %% ============================================
    # SUPERVISOR AGENT → ALL MODELS
    %% ============================================
    subgraph SUP_SUP ["SUPERVISOR AGENT — Central Orchestrator"]
        SUP1[Route user request]
        SUP2[Monitor stack health]
        SUP3[Approve stack switch]
        SUP4[Track session state]
    end

    SUP1 --> O1[Ornith-1.5-9B<br/>port 8080<br/>Chat/RAG/VLM]
    SUP1 --> Q1[Qwen3-14B<br/>port 8083<br/>Reasoning]
    SUP1 --> U1[UI-TARS-1.5-7B<br/>port 8081<br/>Computer Use]
    SUP1 --> SE1[Security-7B<br/>port 8082<br/>Security Research]
    SUP1 --> F1[Flux.1-schnell<br/>Image Generation]
    SUP1 --> W1[Wan2.1-T2V-14B<br/>Video Generation]
    SUP1 --> K1[Kokoro-82M<br/>TTS CPU]
    SUP1 --> W21[Whisper-tiny<br/>STT CPU]

    SUP2 --> O2[Ornith-1.5-9B<br/>KV cache size]
    SUP2 --> Q2[Qwen3-14B<br/>KV cache size]
    SUP2 --> U2[UI-TARS-1.5-7B<br/>KV cache size]
    SUP2 --> SE2[Security-7B<br/>KV cache size]
    SUP2 --> F2[Flux.1-schnell<br/>VRAM footprint]
    SUP2 --> W2[Wan2.1-T2V-14B<br/>VRAM footprint]

    SUP3 --> O3[Unload Ornith?]
    SUP3 --> Q3[Unload Qwen3-14B?]
    SUP3 --> U3[Unload UI-TARS?]
    SUP3 --> SE3[Unload Security-7B?]
    SUP3 --> F3[Unload Flux?]
    SUP3 --> W3[Unload Wan2.1-T2V-14B?]

    SUP4 --> O4[Session ID + history]
    SUP4 --> Q4[Session ID + history]
    SUP4 --> U4[Session ID + history]
    SUP4 --> SE4[Session ID + history]

    %% ============================================
    # INTENT CLASSIFIER → MODELS
    %% ============================================
    subgraph IC_IC ["INTENT CLASSIFIER — Request Classification"]
        IC1[Analyze user input]
        IC2[Extract keywords]
        IC3[Semantic similarity]
    end

    IC1 --> IC_O[Ornith-1.5-9B<br/>General chat]
    IC1 --> IC_Q[Qwen3-14B<br/>Reasoning/math]
    IC1 --> IC_U[UI-TARS-1.5-7B<br/>Computer use]
    IC1 --> IC_SE[Security-7B<br/>Security research]
    IC1 --> IC_F[Flux.1-schnell<br/>Image gen]
    IC1 --> IC_W[Wan2.1-T2V-14B<br/>Video gen]

    %% ============================================
    # CONTEXT ANALYZER → MODELS
    %% ============================================
    subgraph CA_CA ["CONTEXT ANALYZER — Context Window"]
        CA1[Count conversation tokens]
        CA2[Count RAG chunks]
        CA3[Count image frames]
    end

    CA1 --> CA_O[Ornith-1.5-9B<br/>64K GPU → 256K CPU]
    CA1 --> CA_Q[Qwen3-14B<br/>128K GPU native]

    %% ============================================
    # VRAM MONITOR → MODELS
    %% ============================================
    subgraph VM_VM ["VRAM MONITOR — GPU Memory Tracking"]
        VM1[Read nvidia-smi]
        VM2[Track per-model allocation]
        VM3[Calculate free VRAM]
    end

    VM1 --> VM_O[Ornith-1.5-9B<br/>~5.8 GB]
    VM1 --> VM_Q[Qwen3-14B<br/>~9.0 GB]
    VM1 --> VM_U[UI-TARS-1.5-7B<br/>~5.0 GB]
    VM1 --> VM_SE[Security-7B<br/>~4.7 GB]
    VM1 --> VM_F[Flux.1-schnell<br/>~7.8 GB]
    VM1 --> VM_W[Wan2.1-T2V-14B<br/>~10.5 GB]

    %% ============================================
    # STACK SWITCH CONTROLLER → MODELS
    %% ============================================
    subgraph SWC_SWC ["STACK SWITCH CONTROLLER — Load/Unload"]
        SWC1[Send shutdown signal]
        SWC2[Wait for termination]
        SWC3[Clear CUDA cache]
        SWC4[Start llama-server]
        SWC5[Load diffusers pipeline]
    end

    SWC1 --> SWC_O[Ornith-1.5-9B<br/>llama-server stop]
    SWC1 --> SWC_Q[Qwen3-14B<br/>llama-server stop]
    SWC1 --> SWC_U[UI-TARS-1.5-7B<br/>llama-server stop]
    SWC1 --> SWC_SE[Security-7B<br/>llama-server stop]

    SWC4 --> SWC_O2[Ornith-1.5-9B<br/>llama-server start]
    SWC4 --> SWC_Q2[Qwen3-14B<br/>llama-server start]
    SWC4 --> SWC_U2[UI-TARS-1.5-7B<br/>llama-server start]
    SWC4 --> SWC_SE2[Security-7B<br/>llama-server start]

    SWC5 --> SWC_F2[Flux.1-schnell<br/>diffusers load]
    SWC5 --> SWC_W2[Wan2.1-T2V-14B<br/>diffusers load]

    %% ============================================
    # STYLING
    %% ============================================
    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:3px
    classDef model_gpu fill:#fff3e0,stroke:#e65100,stroke-width:3px
    classDef model_gen fill:#ffe0b2,stroke:#ef6c00,stroke-width:3px
    classDef model_cpu fill:#e8f5e9,stroke:#1b5e20,stroke-width:3px

    class SUP_SUP,SUP1,SUP2,SUP3,SUP4 agent
    class IC_IC,IC1,IC2,IC3 agent
    class CA_CA,CA1,CA2,CA3 agent
    class VM_VM,VM1,VM2,VM3 agent
    class SWC_SWC,SWC1,SWC2,SWC3,SWC4,SWC5 agent
    class O,Q,U,SE model_gpu
    class F,W model_gen
    class K,W21 model_cpu
```
