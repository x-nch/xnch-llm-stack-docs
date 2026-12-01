# Agent → Model Mapping

```mermaid
graph LR
    %% Agents
    subgraph Agents ["Agents"]
        SUP[Supervisor Agent<br/>Router + Switcher]
        IC[Intent Classifier]
        CA[Context Analyzer]
        VM[VRAM Monitor]
        SWC[Stack Switch Controller]
    end

    %% Models
    subgraph Models ["GPU Models (llama.cpp)"]
        O[Ornith-1.5-9B<br/>port 8080<br/>~5.8 GB]
        Q[Qwen3-14B<br/>port 8083<br/>~9.0 GB]
        U[UI-TARS-1.5-7B<br/>port 8081<br/>~5.0 GB]
        SE[Security-7B<br/>port 8082<br/>~4.7 GB]
        F[Flux.1-schnell NF4<br/>diffusers<br/>~7.8 GB]
        W[Wan2.1-T2V-14B NF4<br/>diffusers<br/>~10.5 GB]
    end

    subgraph Audio ["CPU Audio"]
        K[Kokoro-82M<br/>TTS]
        W2[Whisper-tiny<br/>STT]
    end

    %% Supervisor interactions
    SUP -->|Route chat| O
    SUP -->|Route reasoning| Q
    SUP -->|Route GUI| U
    SUP -->|Route security| SE
    SUP -->|Load/unload| F
    SUP -->|Load/unload| W
    SUP -->|Route TTS| K
    SUP -->|Route STT| W2

    %% Intent Classifier interactions
    IC -->|General chat| O
    IC -->|Reasoning| Q
    IC -->|Computer use| U
    IC -->|Security| SE
    IC -->|Image gen| F
    IC -->|Video gen| W

    %% Context Analyzer interactions
    CA -->|Context length| O
    CA -->|Context length| Q

    %% VRAM Monitor interactions
    VM -->|Monitor| O
    VM -->|Monitor| Q
    VM -->|Monitor| U
    VM -->|Monitor| SE
    VM -->|Monitor| F
    VM -->|Monitor| W

    %% Switch Controller interactions
    SWC -->|Start/stop| O
    SWC -->|Start/stop| Q
    SWC -->|Start/stop| U
    SWC -->|Start/stop| SE
    SWC -->|Load/unload| F
    SWC -->|Load/unload| W

    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef model fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef audio fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px

    class SUP,IC,CA,VM,SWC agent
    class O,Q,U,SE,F,W model
    class K,W2 audio
```

---

## Agent → Model Interaction Summary

| Agent | Models Controlled | Models Monitored | Primary Interaction |
|-------|-------------------|------------------|---------------------|
| Supervisor | All 8 | 6 GPU models | Route requests, start/stop servers |
| Intent Classifier | 6 LLM/gen models | None | Classify intent, route to model |
| Context Analyzer | 2 (Ornith, Qwen3-14B) | None | Set context length, KV offload |
| VRAM Monitor | 6 GPU models | 6 GPU models | Track allocation, alert on pressure |
| Switch Controller | 6 (llama-server + diffusers) | 6 GPU models | Load/unload, verify VRAM, rollback |

---

## Model → Agent Reverse Mapping

| Model | Controlling Agents | Operations |
|-------|-------------------|------------|
| Ornith-1.5-9B | Supervisor, Intent Classifier, Context Analyzer, VRAM Monitor, Switch Controller | Route chat, classify intent, set context, monitor VRAM, start/stop |
| Qwen3-14B | Supervisor, Intent Classifier, Context Analyzer, VRAM Monitor, Switch Controller | Route reasoning, classify intent, set context, monitor VRAM, start/stop |
| UI-TARS-1.5-7B | Supervisor, Intent Classifier, VRAM Monitor, Switch Controller | Route GUI actions, classify intent, monitor VRAM, start/stop |
| Qwen2.5-7B-abliterated | Supervisor, Intent Classifier, VRAM Monitor, Switch Controller | Route security queries, classify intent, monitor VRAM, start/stop |
| Flux.1-schnell NF4 | Supervisor, Intent Classifier, VRAM Monitor, Switch Controller | Route image gen, classify intent, monitor VRAM, load/unload |
| Wan2.1-T2V-14B NF4 | Supervisor, Intent Classifier, VRAM Monitor, Switch Controller | Route video gen, classify intent, monitor VRAM, load/unload |
| Kokoro-82M | Supervisor | Route TTS (always loaded, CPU) |
| Whisper-tiny | Supervisor | Route STT (always loaded, CPU) |
