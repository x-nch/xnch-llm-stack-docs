# Workflow Diagrams (5 stacks)

## W1: General Chat with RAG

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant IC as Intent Classifier
    participant CA as Context Analyzer
    participant VM as VRAM Monitor
    participant O as Ornith-1.5-9B 8080
    participant Q as Qwen3-14B 8083
    participant P as pgvector RAG
    participant K as Kokoro-82M TTS CPU

    U->>G: Message + optional file
    G->>S: Route request
    S->>IC: Classify intent
    IC-->>S: general_chat/reasoning/rag
    S->>CA: Analyze context
    CA-->>S: context + KV/offload need
    S->>VM: Check VRAM
    VM-->>S: Stack 1/3 available
    alt Reasoning/long context
        S->>Q: Route to Qwen3-14B
    else Default chat
        S->>O: Route to Ornith
    end
    alt File uploaded
        S->>P: Ingest/search chunks
        P-->>S: Top-K context
    end
    S-->>G: Stream response
    opt TTS click-to-play
        G->>K: Synthesize
        K-->>G: WAV
    end
```

## W2: Computer Use Automation

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant VM as VRAM Monitor
    participant SC as Switch Controller
    participant UIT as UI-TARS-1.5-7B 8081

    U->>G: Screenshot + task
    G->>S: Route request
    S->>VM: UI-TARS loaded? conflicting gen model?
    alt Conflict/not loaded
        S->>SC: Unload conflicting model, load UI-TARS
        SC-->>S: Ready
    end
    S->>UIT: Screenshot + task
    UIT-->>S: Structured action JSON + reasoning
    S-->>G: Display action
```

## W3: Security Research

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant SE as Security-7B 8082
    participant P as pgvector RAG

    U->>G: Security query + optional files
    G->>S: Route request
    S->>SE: Load/route (Stack 1 or 2)
    opt Files/docs
        S->>P: Retrieve security context
        P-->>SE: Top-K chunks
    end
    SE-->>G: Analysis (abliterated mode as configured)
```

## W4: Image Generation (Stack 4)

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant SC as Switch Controller
    participant F as Flux.1-schnell NF4

    U->>G: Image prompt
    G->>S: Route request
    S->>SC: Unload conflicting model if needed
    SC->>F: Load Flux NF4 (T5 on CPU)
    F-->>S: Image
    S-->>G: Display image
    S->>SC: Unload Flux, clear CUDA cache
```

## W5: Video Generation (Stack 4)

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant SC as Switch Controller
    participant W as Wan2.1-T2V NF4

    U->>G: Video prompt
    G->>S: Route request
    S->>SC: Ensure UI-TARS unloaded (critical for 14B)
    SC->>W: Load Wan NF4 (text encoder on CPU)
    W-->>S: Video frames/file
    S-->>G: Display video
    S->>SC: Unload Wan, clear CUDA cache
```

## W6: WebUI Development (Stack 5)

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant VM as VRAM Monitor
    participant C as Qwen2.5-Coder-14B 8084
    participant P as pgvector RAG

    U->>G: UI/code request + framework + files
    G->>S: Route request
    S->>VM: Check Stack 5/VRAM
    VM-->>S: Available
    S->>C: Load/route to Coder-14B
    opt Component/docs RAG
        S->>P: Retrieve code/design snippets
        P-->>C: Top-K context
    end
    C-->>G: Code + explanation
    G-->>U: Code block / preview / download
```
