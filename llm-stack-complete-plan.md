# LLM Stack — Complete Architecture & Implementation Plan

**Document Version:** 2.0  
**Status:** Final — Ready for Implementation  
**Hardware:** NVIDIA RTX 3090 (24 GB VRAM, ~22 GB usable), 48 GB CPU RAM, Linux  
**Mode:** Build  
**Repository:** https://github.com/x-nch/xnch-llm-stack-docs  

---

# Table of Contents

1. [Overview](#overview)
2. [Hardware Requirements & VRAM Budget](#hardware-requirements--vram-budget)
3. [Model Inventory](#model-inventory)
4. [Four Stack Architectures](#four-stack-architectures)
5. [Agent Definitions](#agent-definitions)
6. [Workflow Specifications](#workflow-specifications)
7. [Interface Layer](#interface-layer)
8. [Auto Stack Switch Mechanism](#auto-stack-switch-mechanism)
9. [RAG Setup Plan](#rag-setup-plan)
10. [State & Session Management](#state--session-management)
11. [Error Handling & Fallbacks](#error-handling--fallbacks)
12. [Installation Order](#installation-order)
13. [Configuration Reference](#configuration-reference)
14. [Usage Workflows](#usage-workflows)
15. [Troubleshooting](#troubleshooting)
16. [Safety & Compliance](#safety--compliance)

---

# 1. Overview

This document describes a complete LLM stack architecture designed to run on a single NVIDIA RTX 3090 with 48 GB system RAM. The system consists of four compatible stacks, each optimized for a different workflow, unified by a Gradio web UI with an intelligent orchestrator that manages model loading/unloading, context routing, and automatic stack switching with manual confirmation.

## Design Constraints

| Constraint | Value |
|------------|-------|
| GPU VRAM | ~22 GB usable (24 GB total minus driver reservation) |
| System RAM | 48 GB |
| Headroom reserve | 3 GB per stack (~19 GB available for weights + KV + overhead) |
| Max concurrent users | 2 (Stack 1 only) |
| OS | Linux |
| Network | Localhost + from this Mac (LAN) |
| Auth | Simple username/password |

---

# 2. Hardware Requirements & VRAM Budget

## VRAM Math

```
usable_VRAM = 22 GB
headroom_reserve = 3 GB
budget_for_weights_KV_overhead = 19 GB
```

## Per-Stack VRAM Budget

| Stack | Models Concurrent | Max Context | VRAM Used | Headroom |
|-------|-------------------|-------------|-----------|----------|
| **Stack 1** | Ornith-9B + UI-TARS-7B + Security-7B | Ornith 64K, others 8K | ~18.3 GB | ~3.7 GB |
| **Stack 2** | Security-7B + UI-TARS-7B + Ornith-9B | Security 128K, others 8–16K | ~19.0 GB | ~3.0 GB |
| **Stack 3** | Qwen3-14B only | 128K | ~12.6 GB | ~9.4 GB |
| **Stack 4** | Ornith-9B + 1 gen model (UI-TARS OR Flux OR Wan2.1) | Ornith 16K → 64K CPU | ~10.3–16.8 GB | ~2.2–8.7 GB |

---

# 3. Model Inventory

All LLM models are Q4_K_M quantized GGUF format. Generative models use NF4 quantization via diffusers.

| Model | HF Repo | Format | Size | Stacks |
|-------|---------|--------|------|--------|
| Ornith-1.5-9B | `bartowski/Ornith-1.5-9B-GGUF` | Q4_K_M GGUF | ~5.8 GB | 1, 2, 4 |
| Qwen3-14B | `bartowski/Qwen3-14B-GGUF` | Q4_K_M GGUF | ~9 GB | 3 |
| UI-TARS-1.5-7B | `Mungert/UI-TARS-1.5-7B-GGUF` | Q4_K_M GGUF + mmproj | ~5.0 GB | 1, 2, 4 |
| Qwen2.5-7B-Instruct-abliterated | `mradermacher/Qwen2.5-7B-Instruct-abliterated-i1-GGUF` | Q4_K_M GGUF | ~4.7 GB | 1, 2 |
| Kokoro-82M (TTS, CPU) | `hexgrad/Kokoro-82M` | CPU | ~0.16 GB | 1, 2, 3, 4 |
| Whisper-tiny (STT, CPU) | `openai/whisper-tiny` | CPU | ~0.08 GB | 1, 2, 3, 4 |
| Flux.1-schnell (NF4, diffusers) | `black-forest-labs/FLUX.1-schnell` | NF4 transformer | ~7.8 GB GPU | 4 |
| Wan2.1-T2V-14B (NF4, diffusers) | `Wan-AI/Wan2.1-T2V-14B` | NF4 transformer | ~10.5 GB GPU | 4 |
| Wan2.1-T2V-1.3B (NF4, diffusers) | `Wan-AI/Wan2.1-T2V-1.3B` | NF4 transformer | ~4.0 GB GPU | 4 (alt) |

---

# 4. Four Stack Architectures

## Stack 1 — All-in-One: Chat + GUI + Security (2 Users Concurrent)

**Best for:** General chat, computer-use automation, security research, all in one stack

### Models Concurrent
| Role | Model | Context | VRAM |
|------|-------|---------|------|
| Chat/RAG/VLM | Ornith-1.5-9B Q4_K_M | 64K GPU → 256K CPU offload | ~5.8 GB weights + ~2.4 GB KV |
| Computer Use/GUI | UI-TARS-1.5-7B Q4_K_M | 8K per user | ~4.8 GB weights + ~0.2 GB KV ×2 |
| Security Research | Qwen2.5-7B-Instruct-abliterated Q4_K_M | 8K per user | ~4.7 GB weights + ~0.5 GB KV ×2 |
| TTS | Kokoro-82M | CPU | 0 VRAM |
| STT | Whisper-tiny | CPU | 0 VRAM |

### llama.cpp Flags

**Ornith (port 8080):**
```
-m Ornith-1.5-9B-Q4_K_M.gguf -c 131072 -ngl 99 -kvq q4_0 --offload-kvq -b 512 --port 8080
```

**UI-TARS (port 8081):**
```
-m UI-TARS-1.5-7B-q4_k.gguf --mmproj UI-TARS-1.5-7B-mmproj.gguf -c 8192 -ngl 99 -kvq q4_0 -b 512 --port 8081
```

**Security (port 8082):**
```
-m Qwen2.5-7B-Instruct-abliterated-Q4_K_M.gguf -c 32768 -ngl 99 -kvq q4_0 -b 512 --port 8082
```

---

## Stack 2 — Max Security Context (1 User)

**Best for:** Security research with maximum 128K context, secondary chat/GUI

### Models Concurrent
| Role | Model | Context | VRAM |
|------|-------|---------|------|
| Security Research | Qwen2.5-7B-Instruct-abliterated Q4_K_M | 128K GPU | ~4.7 GB weights + ~1.9 GB KV (q4_0) |
| Computer Use/GUI | UI-TARS-1.5-7B Q4_K_M | 8K GPU | ~4.8 GB weights + ~0.1 GB KV |
| Chat/RAG/VLM | Ornith-1.5-9B Q4_K_M | 16–32K GPU | ~5.8 GB weights + ~0.6 GB KV |
| TTS/STT | Kokoro-82M / Whisper-tiny | CPU | 0 VRAM |

### Critical Requirement
Security KV cache must be **q4_0 quantized** (`--cache-type-k q4_0 --cache-type-v q4_0`). fp16 KV at 128K = 7.5 GB — will NOT fit.

### llama.cpp Flags

**Security (port 8080):**
```
-m Qwen2.5-7B-Instruct-abliterated-Q4_K_M.gguf -c 131072 -ngl 99 --cache-type-k q4_0 --cache-type-v q4_0 -kvo -cram 4096 -b 512 --port 8080
```

---

## Stack 3 — Qwen3-14B Thinking Only (1 User, No UI-TARS)

**Best for:** Dedicated reasoning/thinking, maximum context, clean separation from GUI

### Why Qwen3-14B, Not 32B
Qwen3-32B Q4_K_M = 19.76 GB weights alone — exceeds the 19 GB budget before any KV cache. Qwen3-14B fits comfortably with ~9 GB headroom and full 128K native context.

### Models
| Role | Model | Context | VRAM |
|------|-------|---------|------|
| Thinking/Reasoning | Qwen3-14B Q4_K_M | 128K GPU (native YaRN max) | ~9 GB weights + ~2.6 GB KV |
| TTS | Kokoro-82M | CPU | 0 VRAM |
| STT | Whisper-tiny | CPU | 0 VRAM |

### llama.cpp Flags (port 8080)
```
-m Qwen3-14B-Q4_K_M.gguf -c 131072 -ngl 99 --rope-scaling yarn --rope-scale 4 --yarn-orig-ctx 32768 --cache-type-k q4_0 --cache-type-v q4_0 -kvo -cram 8192 -b 512 --port 8080
```

---

## Stack 4 — Ornith Resident + UI-TARS + Gen Models Load/Unload (1 User)

**Best for:** Chat + computer-use automation + image/video generation

### Architecture Rule
Ornith is always resident. UI-TARS and generative models load/unload one at a time. **UI-TARS and Wan2.1-T2V-14B must NEVER be resident simultaneously.**

### Models
| Role | Model | Location | VRAM | State |
|------|-------|----------|------|-------|
| LLM/RAG/VLM (resident) | Ornith-1.5-9B Q4_K_M | GPU | ~5.8 GB weights + ~0.5 GB KV (16K) | Always resident |
| Computer Use (onload/offload) | UI-TARS-1.5-7B Q4_K_M | GPU | ~5.0 GB | Load/unload |
| Image Gen (onload/offload) | Flux.1-schnell NF4 | GPU (temp) | ~7.8 GB (T5-XXL on CPU) | Load/unload |
| Video Gen (onload/offload) | Wan2.1-T2V-14B NF4 | GPU (temp) | ~10.5 GB (UMT5-XXL on CPU) | Load/unload |
| TTS/STT | Kokoro-82M / Whisper-tiny | CPU | 0 VRAM | CPU |

### VRAM — Ornith + ONE onload model

| Onload Model | Total VRAM | Headroom | Feasible? |
|-------------|------------|----------|-----------|
| UI-TARS-7B | ~11.3 GB | ~7.7 GB | ✅ |
| Flux.1-schnell NF4 | ~14.1 GB | ~4.9 GB | ✅ |
| Wan2.1-T2V-1.3B NF4 | ~10.3 GB | ~8.7 GB | ✅ |
| Wan2.1-T2V-14B NF4 | ~16.8 GB | ~2.2 GB | ⚠️ Tight |

### Forbidden Combinations
- UI-TARS + Wan2.1-T2V-14B: ~21.4 GB ❌
- Flux NF4 + Wan2.1-T2V-14B: ~24.2 GB ❌

---

# 5. Agent Definitions

## 5.1 Supervisor Agent (Router + Stack Switcher)

**Role:** Central intelligence that receives all requests, classifies intent, analyzes context, monitors VRAM, and routes to the appropriate stack/model.

**Responsibilities:**
- Receive input from any interface (Gradio, REST, CLI)
- Classify user intent
- Analyze conversation context length and complexity
- Monitor real-time VRAM usage across all models
- Propose stack switches (requires manual confirmation)
- Track per-user session state and conversation history

**Decision Inputs:**
- User intent classification
- Current VRAM availability
- Active stack and its memory footprint
- User session history
- Context length requirements
- Model availability (loaded vs. unloaded)

**Decision Outputs:**
- Target stack ID
- Target model within stack
- Required context length
- KV cache offload settings
- Audio pipeline routing (TTS/STT)

## 5.2 Intent Classifier Agent

**Role:** Determines what the user wants to do.

| Intent | Patterns | Target Stack | Target Model |
|--------|----------|--------------|--------------|
| General Chat | "hello", "explain", "write" | Stack 1 or 3 | Ornith / Qwen3-14B |
| Reasoning | "solve", "math", "logic" | Stack 3 | Qwen3-14B |
| Computer Use | "click", "open", "navigate" | Stack 1 or 4 | UI-TARS |
| Security Research | "vulnerability", "exploit", "CVE" | Stack 1 or 2 | Security-7B |
| Image Gen | "generate image", "create picture" | Stack 4 | Flux.1-schnell |
| Video Gen | "generate video", "animate" | Stack 4 | Wan2.1-T2V-14B |
| RAG Query | "search my docs", "find in pdf" | Any | Any (with RAG context) |

**Method:** Keyword matching + semantic similarity + LLM-based classification for ambiguous cases.

## 5.3 Context Analyzer Agent

**Role:** Evaluates conversation context to determine required context window size.

**Metrics:**
- Current conversation token count
- Document/page count in RAG context
- Image/video frame count
- Expected response length

**Output:** Recommended context length and whether CPU KV offload is needed.

## 5.4 VRAM Monitor Agent

**Role:** Real-time monitoring of GPU memory usage.

**Metrics:** Total VRAM used, per-model allocation, free VRAM, KV cache size, activation spikes.

## 5.5 Stack Switch Controller Agent

**Role:** Executes stack transitions safely with manual confirmation.

**Operations:** Load model, unload model, context migration, VRAM verification, rollback on failure.

---

# 6. Workflow Specifications

## W1: General Chat with RAG

1. User submits message + optional file(s)
2. Supervisor classifies intent: "general_chat"
3. Context Analyzer computes required context length
4. VRAM Monitor checks available memory
5. Supervisor selects Stack 1 (Ornith) or Stack 3 (Qwen3-14B)
6. RAG: pgvector search with CLIP/text embeddings, retrieve top-k chunks
7. Assemble context prompt
8. Send to target model via llama-server HTTP API
9. Stream response to Gradio Chatbot
10. TTS: Kokoro-82M generates WAV
11. Save conversation to SQLite

## W2: Computer Use Automation

1. User uploads screenshot + task description
2. Supervisor classifies intent: "computer_use"
3. VRAM Monitor checks if UI-TARS is loaded
4. If not loaded: unload gen model, load UI-TARS
5. Send screenshot + task to UI-TARS
6. Parse structured action output: `{"action": "click", "x": 150, "y": 300}`
7. Display action to user

## W3: Security Research

1. User submits query + optional files
2. Supervisor classifies intent: "security_research"
3. VRAM Monitor checks Stack 2 availability
4. Load Security-7B model if not running
5. RAG search against security knowledge base
6. Send to Security-7B
7. Stream response (abliterated mode — no refusals)

## W4: Image Generation

1. User enters prompt + selects model (Flux.1-schnell)
2. Supervisor classifies intent: "image_gen"
3. VRAM Monitor checks available memory
4. Unload conflicting model (Wan2.1-T2V-14B, UI-TARS if tight)
5. Load Flux.1-schnell NF4 via diffusers (T5-XXL on CPU)
6. Generate image
7. Display and unload model

## W5: Video Generation

1. User enters prompt + selects model (Wan2.1-T2V-14B)
2. Supervisor classifies intent: "video_gen"
3. VRAM Monitor checks memory (~10.5 GB needed)
4. Unload UI-TARS if loaded (cannot coexist)
5. Load Wan2.1-T2V-14B NF4 via diffusers
6. Generate video frames, encode to MP4
7. Display and unload model

---

# 7. Interface Layer

## 7.1 Gradio Web UI (Primary)

| Setting | Value |
|---------|-------|
| Host | `127.0.0.1` |
| Port | `7860` |
| Auth | Simple username/password |
| Access | Localhost + from this Mac (LAN) |
| Theme | x-nch.com |
| Public sharing | Disabled |

## 7.2 5-Tab Layout

| Tab | Route To | Model | Purpose |
|-----|----------|-------|---------|
| **1. Chat** | Ornith (8080) | Ornith-1.5-9B | Chat, RAG, long context, audio |
| **2. Computer Use** | UI-TARS (8081) | UI-TARS-1.5-7B | Screenshot → action |
| **3. Security Research** | Security (8082) | Qwen2.5-7B-abliterated | Security Q&A, code analysis |
| **4. Media Gen** | Diffusers (local) | Flux / Wan2.1 | Image/video generation |
| **5. Settings** | All models | Orchestrator | Load/unload, thresholds, stats |

## 7.3 REST API (Secondary)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/chat` | POST | Send message to active model |
| `/computer-use` | POST | Screenshot + task → action |
| `/security-query` | POST | Security analysis |
| `/generate-image` | POST | Image generation |
| `/generate-video` | POST | Video generation |
| `/stack/switch` | POST | Manual stack switch |
| `/stack/status` | GET | Current stack status |
| `/vram/status` | GET | Real-time VRAM usage |
| `/conversation/{id}` | GET | Conversation history |
| `/rag/ingest` | POST | Ingest document to vector store |
| `/rag/query` | POST | Semantic search |

## 7.4 CLI Agent (Tertiary)

```bash
xnch-chat --message "Hello" --stack 1 --context 8192
xnch-computer-use --screenshot screen.png --task "Click submit"
xnch-security --query "Check SQL injection" --file code.py
xnch-gen-image --prompt "Cyberpunk city" --model flux-schnell
xnch-stack switch --stack 2
xnch-stack status
xnch-stack vram
```

---

# 8. Auto Stack Switch Mechanism

## 8.1 Switch Triggers (Manual Confirmation Required)

All stack switches require explicit user confirmation via Gradio dialog.

| Trigger | Condition | Action |
|---------|-----------|--------|
| Intent Change | User switches from chat to computer-use | Propose Stack 1/4 (UI-TARS) |
| Context Overflow | Conversation exceeds current model's context | Propose Stack 3 (Qwen3-14B, 128K) |
| VRAM Pressure | VRAM usage > 90% | Propose unloading non-essential models |
| Media Request | User requests image/video | Propose Stack 4 + load gen model |
| Security Query | User asks security-specific question | Propose Stack 2 (Security-7B) |

## 8.2 Switch Confirmation Dialog

```
"Switch from Stack 1 to Stack 2?
Models to unload: UI-TARS
Models to load: Security-7B (128K context)
Estimated time: 5-10 seconds
[Confirm] [Cancel]"
```

## 8.3 Switch Execution Protocol

1. Save current conversation state to SQLite
2. Identify models to unload
3. Send shutdown signal to llama-server process
4. Wait for process termination (max 10 seconds)
5. Run `torch.cuda.empty_cache()` for diffusers models
6. Verify VRAM freed (poll nvidia-smi)
7. Load target stack models
8. Restore conversation state
9. Return success/failure

---

# 9. RAG Setup Plan

## 9.1 Architecture

```
Ingestion: Files → Chunker → Dual Embedder (BGE + CLIP) → pgvector
Retrieval: Query → Dual Embed → Dual Search → Rerank → Top-K → Context Assembly → LLM
```

## 9.2 Embedding Strategy (Dual BGE+CLIP with Reranking)

| Content Type | Primary Embedder | Secondary Embedder | Dimension |
|--------------|-----------------|-------------------|-----------|
| Text chunks | BGE-small-en-v1.5 | CLIP text encoder | 384 / 512 |
| Images | CLIP ViT-B/32 | — | 512 |
| Video frames | CLIP ViT-B/32 per frame | — | 512 |

**Retrieval Pipeline:**
1. Dual embed query (BGE + CLIP)
2. Dual search pgvector (cosine similarity on both columns)
3. Merge results from both indexes
4. Cross-encoder reranks combined results
5. Return Top-K (5–8)
6. Assemble context for LLM

## 9.3 pgvector Schema

```sql
CREATE TABLE rag_documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content TEXT,
    doc_type TEXT,           -- 'text', 'image', 'video-frame'
    source_path TEXT,
    doc_id TEXT,
    chunk_index INTEGER,
    timestamp_sec FLOAT,
    page_no INTEGER,
    metadata JSONB,
    embedding_bge VECTOR(384),
    embedding_clip VECTOR(512),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX ON rag_documents USING hnsw (embedding_bge vector_cosine_ops);
CREATE INDEX ON rag_documents USING hnsw (embedding_clip vector_cosine_ops);
CREATE INDEX ON rag_documents (doc_type);
CREATE INDEX ON rag_documents (doc_id);
```

## 9.4 Chunk Sizes

| Content Type | Chunk Size | Overlap |
|--------------|-----------|---------|
| General text | 512 chars | 100 chars |
| Code | 1000 chars | 200 chars |
| PDF documents | 512 chars | 100 chars |
| Video frame captions | 256 chars | 50 chars |

## 9.5 Video Frame Extraction

**Method:** Scene-change detection using ffmpeg (`select='gt(scene,0.3)'`)

**Why:** More efficient than fixed fps; captures scene transitions for better video understanding.

---

# 10. State & Session Management

## Session Model (SQLite)

```json
{
  "session_id": "uuid",
  "user_id": "user_1",
  "stack_id": 1,
  "active_model": "ornith-1.5-9b",
  "context_length": 8192,
  "conversation_history": [...],
  "rag_context": [...],
  "created_at": "...",
  "last_activity": "..."
}
```

**Persistence:** SQLite database at `/Users/xnch/.xnch/data/llm-stack/conversations.db`

**Auto-save:** After each turn  
**Auto-load:** On session start (stack-specific)  
**Retention:** Configurable (default: 30 days)

---

# 11. Error Handling & Fallbacks

| Error | Detection | Fallback |
|-------|-----------|----------|
| CUDA OOM | llama-server error | Unload non-essential model, reduce context, retry |
| Model load failure | Exit code ≠ 0 | Alert user, suggest alternative stack |
| VRAM > 95% | VRAM Monitor alert | Auto-unload gen model, reduce Ornith context |
| RAG empty result | 0 rows returned | Proceed without RAG context |
| Audio input failure | Whisper-tiny error | Fall back to text-only input |
| TTS failure | Kokoro error | Return text-only |
| Stack switch timeout | Process doesn't terminate in 10s | Force kill, retry load |

---

# 12. Installation Order

## Phase 1: System Preparation

```bash
nvidia-smi          # Verify GPU
free -h             # Verify 48 GB RAM
psql -c "SELECT extname FROM pg_extension WHERE extname='pgvector';"  # Verify pgvector
```

## Phase 2: Build llama.cpp with CUDA

```bash
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make LLAMA_CUDA=1
```

## Phase 3: Python Environment

```bash
python3 -m venv ~/llm-stack-venv
source ~/llm-stack-venv/bin/activate
pip install gradio requests torch diffusers transformers bitsandbytes soundfile kokoro whisper psycopg2-binary
```

## Phase 4: Download Model Weights

Store in `/Users/xnch/.xnch/models/llm/`:
- Ornith-1.5-9B Q4_K_M GGUF (~5.8 GB)
- Qwen3-14B Q4_K_M GGUF (~9 GB)
- UI-TARS-1.5-7B Q4_K_M GGUF + mmproj (~5.0 GB)
- Qwen2.5-7B-abliterated Q4_K_M GGUF (~4.7 GB)
- Kokoro-82M, Whisper-tiny (CPU)
- Flux.1-schnell NF4, Wan2.1-T2V-14B NF4 (diffusers)

## Phase 5: Launch Model Servers

Start llama-server instances for each stack's resident models.

## Phase 6: Launch Gradio UI

```bash
python gradio_app.py
# Access at http://127.0.0.1:7860
```

---

# 13. Configuration Reference

```yaml
models:
  ornith:
    path: /Users/xnch/.xnch/models/llm/Ornith-1.5-9B-Q4_K_M.gguf
    port: 8080
    ctx: 131072
    ngl: 99
    kvq: q4_0
    offload_kvq: true
  
  uitars:
    path: /Users/xnch/.xnch/models/llm/UI-TARS-1.5-7B-q4_k.gguf
    mmproj: /Users/xnch/.xnch/models/llm/UI-TARS-1.5-7B-mmproj.gguf
    port: 8081
    ctx: 8192
    ngl: 99
  
  security:
    path: /Users/xnch/.xnch/models/llm/Qwen2.5-7B-Instruct-abliterated-Q4_K_M.gguf
    port: 8082
    ctx: 131072
    kv_type_k: q4_0
    kv_type_v: q4_0
  
  qwen3_14b:
    path: /Users/xnch/.xnch/models/llm/Qwen3-14B-Q4_K_M.gguf
    port: 8083
    ctx: 131072
    rope_scaling: yarn
    rope_scale: 4
```

---

# 14. Usage Workflows

## Chat with RAG (Stack 1 or 4)
1. Open Gradio at `http://127.0.0.1:7860`
2. Chat tab → Upload PDF/text → Type question
3. Model responds with cited sources
4. Click audio output to hear response

## Computer Use (Stack 1, 2, or 4)
1. Computer Use tab → Upload screenshot → Type task
2. Model returns structured action JSON
3. Execute action manually or via automation

## Security Research (Stack 1 or 2)
1. Security Research tab → Upload code → Type query
2. Model analyzes with abliterated mode (no refusals)
3. Returns findings with remediation steps

## Image Generation (Stack 4)
1. Media Gen tab → Select Flux.1-schnell → Type prompt
2. Click Load Model → Generate → View result
3. Click Unload Model before switching models

## Video Generation (Stack 4)
1. Media Gen tab → Select Wan2.1-T2V-14B → Type prompt
2. Click Load Model (ensure UI-TARS unloaded first)
3. Generate → View MP4 → Unload model

---

# 15. Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| CUDA OOM | Too many models resident | Unload unused models; reduce context |
| Slow generation | GPU contention | Run one model at a time |
| Whisper-tiny fails | Audio format | Ensure WAV, 16kHz |
| Flux/Wan2.1 fails | T5-XXL on GPU | Use CPU offload for text encoder |
| Gradio won't start | Port 7860 in use | Kill existing process or change port |
| History lost | Persistence path missing | Create conversations directory |

---

# 16. Safety & Compliance

- **Abliterated models** have no safety refusals. Use only on systems you own or have explicit written authorization to test.
- All processing is local; no data sent to external APIs.
- Monitor GPU temperature during sustained load.
- Respect the 3 GB VRAM headroom reserve to prevent system instability.

---

# Implementation Readiness

All architectural decisions are finalized:
- ✅ 4 stack architectures with VRAM budgets
- ✅ Agent definitions (Supervisor, Intent Classifier, Context Analyzer, VRAM Monitor, Switch Controller)
- ✅ 5 workflow specifications
- ✅ Gradio 5-tab UI with auth, audio, file upload, SQLite persistence
- ✅ Auto stack switch with manual confirmation
- ✅ RAG setup with dual BGE+CLIP embedding, reranking, pgvector schema
- ✅ Critical constraints documented

**Ready for implementation upon final approval.**
