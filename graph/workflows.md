# Workflow Diagrams

## W1: General Chat with RAG

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant IC as Intent Classifier
    participant CA as Context Analyzer
    participant VM as VRAM Monitor
    participant O as Ornith-1.5-9B (port 8080)
    participant Q as Qwen3-14B (port 8083)
    participant P as pgvector RAG
    participant K as Kokoro-82M TTS (CPU)

    U->>G: Message + optional file
    G->>S: Route request
    S->>IC: Classify intent
    IC-->>S: general_chat
    S->>CA: Analyze context
    CA-->>S: 8K-128K context needed
    S->>VM: Check VRAM
    VM-->>S: Stack 1 or 3 available
    S->>O: Route request (default)
    S->>Q: Route request (reasoning alt)
    
    alt File uploaded
        O->>P: Store chunks + embeddings
        P->>O: Return top-K chunks
    end
    
    O->>G: Stream response
    G->>K: TTS synthesis (optional)
    K-->>G: WAV audio
    G->>U: Display text + audio
    S->>S: Save to SQLite
```

---

## W2: Computer Use Automation

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant VM as VRAM Monitor
    participant SC as Switch Controller
    participant UIT as UI-TARS-1.5-7B (port 8081)
    participant F as Flux/Wan (if loaded)

    U->>G: Upload screenshot + task
    G->>S: Route request
    S->>IC: Classify intent
    IC-->>S: computer_use
    S->>VM: Check UI-TARS loaded?
    
    alt UI-TARS not loaded
        VM-->>S: Not loaded
        S->>SC: Unload gen model if active
        SC->>F: Unload diffusers pipeline
        SC-->>S: VRAM freed
        S->>UIT: Start llama-server port 8081
        UIT-->>S: Ready
    end
    
    S->>UIT: Screenshot + task
    UIT-->>S: Action JSON {click, x, y}
    S->>G: Display action
    G->>U: Show structured action
    S->>S: Save to SQLite
```

---

## W3: Security Research

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant SE as Security-7B (port 8082)
    participant P as pgvector RAG
    participant K as Kokoro-82M TTS

    U->>G: Security query + optional files
    G->>S: Route request
    S->>IC: Classify intent
    IC-->>S: security_research
    S->>VM: Check Stack 2
    VM-->>S: Stack 2 available
    S->>SE: Load model (if not running)
    SE-->>S: Ready
    
    alt Files uploaded
        SE->>P: Store + retrieve CVE/docs
        P->>SE: Top-K security docs
    end
    
    S->>SE: Security query + context
    SE-->>S: Analysis (abliterated mode)
    S->>G: Display findings
    G->>K: TTS (optional)
    K-->>G: WAV audio
    G->>U: Display text + audio
    S->>S: Save to SQLite
```

---

## W4: Image Generation (Stack 4)

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant VM as VRAM Monitor
    participant SC as Switch Controller
    participant O as Ornith-1.5-9B (resident)
    participant F as Flux.1-schnell NF4 (diffusers)

    U->>G: Image prompt
    G->>S: Route request
    S->>IC: Classify intent
    IC-->>S: image_gen
    S->>VM: Check VRAM (~7.8 GB needed)
    VM-->>S: Available
    
    alt UI-TARS loaded
        S->>SC: Unload UI-TARS
        SC->>UIT: Stop llama-server
        SC-->>S: VRAM freed
    end
    
    S->>F: Load NF4 pipeline (T5-XXL on CPU)
    F-->>S: Ready
    S->>F: Generate image
    F-->>S: Image file
    S->>G: Display image
    G->>U: Show generated image
    S->>SC: Unload Flux pipeline
    SC->>F: torch.cuda.empty_cache()
    SC-->>S: VRAM freed
```

---

## W5: Video Generation (Stack 4)

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio UI
    participant S as Supervisor
    participant VM as VRAM Monitor
    participant SC as Switch Controller
    participant O as Ornith-1.5-9B (resident)
    participant W as Wan2.1-T2V-14B NF4 (diffusers)

    U->>G: Video prompt
    G->>S: Route request
    S->>IC: Classify intent
    IC-->>S: video_gen
    S->>VM: Check VRAM (~10.5 GB needed)
    VM-->>S: Available
    
    alt UI-TARS loaded
        S->>SC: Unload UI-TARS (CRITICAL)
        SC->>UIT: Stop llama-server
        SC-->>S: VRAM freed
    end
    
    S->>W: Load NF4 pipeline (UMT5-XXL on CPU)
    W-->>S: Ready
    S->>W: Generate video frames
    W-->>S: Video frames
    S->>S: Encode MP4
    S->>G: Display video
    G->>U: Show generated video
    S->>SC: Unload Wan pipeline
    SC->>W: torch.cuda.empty_cache()
    SC-->>S: VRAM freed
```
