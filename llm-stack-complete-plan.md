# LLM Stack — Complete Build Documentation

**Document Version:** 3.1 — Spec Ready (Implementation Pending)
**Status:** Canonical spec; implementation artifacts/VRAM measurements required before build sign-off
**Hardware:** NVIDIA RTX 3090 (24 GB VRAM, ~22 GB usable), 48 GB CPU RAM, Linux  
**Repository:** https://github.com/x-nch/xnch-llm-stack-docs  
**Mode:** Build — File changes and commands permitted  

---

# Table of Contents

1. [Overview](#overview)
2. [Hardware Requirements & VRAM Budget](#hardware-requirements--vram-budget)
3. [Model Inventory](#model-inventory)
4. [Five Stack Architectures](#five-stack-architectures)
5. [Agent Definitions](#agent-definitions)
6. [Workflow Specifications](#workflow-specifications)
7. [Interface Layer — Gradio 6-Tab UI](#interface-layer--gradio-6-tab-ui)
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

This document describes a complete LLM stack architecture designed to run on a single NVIDIA RTX 3090 with 48 GB system RAM. The system consists of **five compatible stacks**, each optimized for a different workflow, unified by a Gradio web UI with an intelligent orchestrator that manages model loading/unloading, context routing, and automatic stack switching with manual confirmation.

## Design Constraints

| Constraint | Value |
|------------|-------|
| GPU VRAM | ~22 GB usable (24 GB total minus driver reservation) |
| System RAM | 48 GB |
| Headroom reserve | 3 GB per stack (~19 GB available for weights + KV + overhead) |
| Max concurrent users | 2 (Stack 1 only, with explicit queueing/KV policy; validate before enabling) |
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
| **Stack 5** | Qwen2.5-Coder-14B Q4_K_M | 128K | ~12.8 GB | ~6.2 GB |

---

# 3. Model Inventory

All LLM models are Q4_K_M quantized GGUF format. Generative models use NF4 quantization via diffusers.

| Model | HF Repo | Format | Size | Stacks |
|-------|---------|--------|------|--------|
| Ornith-1.5-9B | `bartowski/Ornith-1.5-9B-GGUF` | Q4_K_M GGUF | ~5.8 GB | 1, 2, 4 |
| Qwen3-14B | `bartowski/Qwen3-14B-GGUF` | Q4_K_M GGUF | ~9 GB | 3 |
| UI-TARS-1.5-7B | `Mungert/UI-TARS-1.5-7B-GGUF` | Q4_K_M GGUF + mmproj | ~5.0 GB | 1, 2, 4 |
| Qwen2.5-7B-Instruct-abliterated | `mradermacher/Qwen2.5-7B-Instruct-abliterated-i1-GGUF` | Q4_K_M GGUF | ~4.7 GB | 1, 2 |
| Qwen2.5-Coder-14B Q4_K_M | `Qwen/Qwen2.5-Coder-14B-Instruct` | Q4_K_M GGUF | ~9 GB | 5 |
| Kokoro-82M (TTS, CPU) | `hexgrad/Kokoro-82M` | CPU | ~0.16 GB | 1, 2, 3, 4, 5 |
| Whisper-tiny (STT, CPU) | `openai/whisper-tiny` | CPU | ~0.08 GB | 1, 2, 3, 4, 5 |
| Flux.1-schnell (NF4, diffusers) | `black-forest-labs/FLUX.1-schnell` | NF4 transformer | ~7.8 GB GPU | 4 |
| Wan2.1-T2V-14B (NF4, diffusers) | `Wan-AI/Wan2.1-T2V-14B` | NF4 transformer | ~10.5 GB GPU | 4 |
| Wan2.1-T2V-1.3B (NF4, diffusers) | `Wan-AI/Wan2.1-T2V-1.3B` | NF4 transformer | ~4.0 GB GPU | 4 (alt) |

---

# 4. Five Stack Architectures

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

**UI-TARS (port 8081):**
```
-m UI-TARS-1.5-7B-q4_k.gguf --mmproj UI-TARS-1.5-7B-mmproj.gguf -c 8192 -ngl 99 -kvq q4_0 -b 512 --port 8081
```

**Ornith (port 8082):**
```
-m Ornith-1.5-9B-Q4_K_M.gguf -c 32768 -ngl 99 -kvq q4_0 -b 512 --port 8082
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

| Role | Model | Format | Location | VRAM | State |
|------|-------|--------|----------|------|-------|
| LLM / Chat / RAG / VLM (resident) | Ornith-1.5-9B | Q4_K_M GGUF | GPU | ~5.8 GB weights + ~0.5 GB KV (16K) | Always resident |
| Computer Use (onload/offload) | UI-TARS-1.5-7B | Q4_K_M GGUF + mmproj | GPU | ~5.0 GB | Load/unload |
| Image Gen (onload/offload) | Flux.1-schnell | NF4 transformer | GPU (temp) | ~7.8 GB (T5-XXL on CPU) | Load/unload |
| Video Gen (onload/offload) | Wan2.1-T2V-14B | NF4 transformer | GPU (temp) | ~10.5 GB (UMT5-XXL on CPU) | Load/unload |
| TTS / STT | Kokoro-82M / Whisper-tiny | CPU | — | 0 VRAM | CPU |

### VRAM — Ornith + ONE onload model at a time

> **Supported default** means >=3 GB headroom after measured peak. Values below are estimates; validate with the VRAM test matrix before enabling.

| Onload Model | VRAM | Total | Headroom | Status |
|-------------|------|-------|----------|--------|
| UI-TARS-7B | ~5.0 GB | ~11.3 GB | ~7.7 GB | ✅ Supported (estimate) |
| Flux.1-schnell NF4 | ~7.8 GB | ~14.1 GB | ~4.9 GB | ✅ Supported (estimate) |
| Wan2.1-T2V-1.3B NF4 | ~4.0 GB | ~10.3 GB | ~8.7 GB | ✅ Supported (estimate) |
| CogVideoX-2B NF4 | ~4.2 GB | ~10.5 GB | ~8.5 GB | ✅ Supported (estimate) |
| Wan2.1-T2V-14B NF4 | ~10.5 GB | ~16.8 GB | ~2.2 GB | ⚠️ Experimental/tight (<3 GB reserve) |

### Critical Rule

**UI-TARS and Wan2.1-T2V-14B NF4 must NEVER be resident simultaneously.**

| Combination | Total VRAM | Feasible? |
|-------------|------------|-----------|
| UI-TARS (~5.0 GB) + Flux NF4 (~7.8 GB) | ~18.7 GB | ⚠️ Experimental only (~1.3 GB headroom; below 3 GB reserve, not supported default) |
| UI-TARS (~5.0 GB) + Wan2.1-T2V-14B NF4 (~10.5 GB) | ~21.4 GB | ❌ No (exceeds ~19 GB budget) |
| Flux NF4 (~7.8 GB) + Wan2.1-T2V-14B NF4 (~10.5 GB) | ~24.2 GB | ❌ No (exceeds 24 GB card) |

### Load/Unload Workflow

1. **Chat/RAG:** Ornith resident only
2. **Computer Use:** Unload gen model → Load UI-TARS → Use → Unload UI-TARS
3. **Image Gen:** Unload UI-TARS → Load Flux NF4 → Generate → Unload Flux
4. **Video Gen:** Unload UI-TARS → Load Wan2.1-T2V-14B NF4 → Generate → Unload Wan2.1

**Never:** UI-TARS + Wan2.1-T2V-14B resident simultaneously.

### llama.cpp Flags

**Ornith (resident, port 8080):**
```
-m Ornith-1.5-9B-Q4_K_M.gguf -c 16384 -ngl 99 -kvq q4_0 --offload-kvq -b 512 --port 8080
```

**UI-TARS (onload/offload, port 8081):**
```
-m UI-TARS-1.5-7B-q4_k.gguf --mmproj UI-TARS-1.5-7B-mmproj.gguf -c 8192 -ngl 99 -kvq q4_0 -b 512 --port 8081
```

### diffusers Flags (Gen Model, one at a time)

- `torch_dtype=torch.float16` (3090 pre-Ampere — fp16 native, not bf16)
- **Flux NF4:** `BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4")` on transformer; T5-XXL on CPU (`enable_model_cpu_offload()` or precompute `prompt_embeds`)
- **Wan2.1-T2V-14B NF4:** NF4 quantization on transformer; UMT5-XXL on CPU
- `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`
- `del pipe; torch.cuda.empty_cache(); gc.collect()` before loading a different model

---

## Stack 5 — Qwen2.5-Coder-14B WebUI Development (1 User, No UI-TARS)

**Best for:** Web UI development, code generation, HTML/CSS/JS, React/Vue components, dashboard creation

### Why Qwen2.5-Coder-14B, Not Qwen2.5-Coder-32B

Qwen2.5-Coder-32B Q4_K_M = ~19.8 GB weights alone — exceeds the 19 GB budget before any KV cache. Qwen2.5-Coder-14B fits comfortably with ~6 GB headroom and supports up to 128K context.

### Models

| Role | Model | Context | VRAM |
|------|-------|---------|------|
| Code Generation / WebUI Dev | Qwen2.5-Coder-14B Q4_K_M | 128K GPU | ~9 GB weights + ~3.8 GB KV |
| TTS | Kokoro-82M | CPU | 0 VRAM |
| STT | Whisper-tiny | CPU | 0 VRAM |

### llama.cpp Flags (port 8084)

```
-m Qwen2.5-Coder-14B-Q4_K_M.gguf -c 131072 -ngl 99 --cache-type-k q4_0 --cache-type-v q4_0 -kvo -cram 8192 -b 512 --port 8084
```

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
| Image Gen | "generate image", "create picture", "draw" | Stack 4 | Flux.1-schnell |
| Video Gen | "generate video", "create video", "animate" | Stack 4 | Wan2.1-T2V-14B |
| WebUI Dev | "create website", "build dashboard", "write HTML", "React component", "CSS" | Stack 5 | Qwen2.5-Coder-14B |
| RAG Query | "search my docs", "find in pdf" | Any | Any (with RAG context) |

**Method:** Keyword matching + semantic similarity + LLM-based classification for ambiguous cases.

## 5.3 Context Analyzer Agent

**Role:** Evaluates conversation context to determine required context window size.

**Metrics:**
- Current conversation token count
- Document/page count in RAG context
- Image/video frame count
- Expected response length

**Output:** Recommended context length (1K, 4K, 8K, 16K, 32K, 64K, 128K) and whether CPU KV offload is needed.

## 5.4 VRAM Monitor Agent

**Role:** Real-time monitoring of GPU memory usage.

**Metrics:** Total VRAM used, per-model VRAM allocation, free VRAM, KV cache size per model, activation memory spikes.

**Output:** VRAM availability report, switch recommendations, OOM risk alerts.

## 5.5 Stack Switch Controller Agent

**Role:** Executes stack transitions safely.

**Operations:**
- Load model (llama-server start or diffusers load)
- Unload model (llama-server stop or diffusers unload + `torch.cuda.empty_cache()`)
- Context migration (save conversation state before switch)
- VRAM verification before load
- Rollback on failure

---

# 6. Workflow Specifications

## W1: General Chat with RAG

**Trigger:** User sends message in Chat tab with optional document upload.

**Steps:**
1. User submits message + optional file(s)
2. Supervisor classifies intent: "general_chat"
3. Context Analyzer computes required context length
4. VRAM Monitor checks available memory
5. Supervisor selects Stack 1 (Ornith) or Stack 3 (Qwen3-14B) based on reasoning needs
6. If RAG: pgvector search with CLIP/text embeddings, retrieve top-k chunks
7. Assemble context prompt with retrieved documents
8. Send to target model via llama-server HTTP API
9. Stream response to Gradio Chatbot
10. If TTS enabled: send response to Kokoro-82M (CPU), generate WAV
11. Save conversation to persistence layer
12. Return text + audio to user

**Models involved:** Ornith-9B (default) or Qwen3-14B (reasoning), Kokoro-82M (TTS), Whisper-tiny (STT if audio input)

## W2: Computer Use Automation

**Trigger:** User uploads screenshot + task in Computer Use tab.

**Steps:**
1. User uploads screenshot image + task description
2. Supervisor classifies intent: "computer_use"
3. VRAM Monitor checks if UI-TARS is loaded
4. If not loaded: unload any gen model, load UI-TARS (port 8081)
5. Send screenshot + task to UI-TARS via llama-server
6. Parse structured action output: `{"action": "click", "x": 150, "y": 300}`
7. Display action to user with reasoning
8. User executes action manually (or via automation script)
9. Save conversation

**Models involved:** UI-TARS-7B

**Constraint:** UI-TARS cannot be resident with Wan2.1-T2V-14B. If video gen model is loaded, unload it first.

## W3: Security Research

**Trigger:** User submits security query + optional code/document upload.

**Steps:**
1. User submits query + optional files
2. Supervisor classifies intent: "security_research"
3. VRAM Monitor checks Stack 2 availability
4. Load Security-7B model if not running
5. RAG search against security knowledge base (CVE docs, etc.)
6. Assemble context with retrieved security documents
7. Send to Security-7B (port 8082)
8. Stream response with abliterated mode (no refusals)
9. Save conversation

**Models involved:** Qwen2.5-7B-abliterated, Kokoro-82M (optional TTS)

## W4: Image Generation

**Trigger:** User submits image prompt in Media Gen tab.

**Steps:**
1. User enters prompt + selects model (Flux.1-schnell default)
2. Supervisor classifies intent: "image_gen"
3. VRAM Monitor checks available memory (~7.8 GB needed for Flux NF4)
4. Unload any conflicting model (Wan2.1-T2V-14B, UI-TARS if tight)
5. Load Flux.1-schnell NF4 via diffusers (T5-XXL on CPU)
6. Generate image with specified steps/guidance
7. Save image to output directory
8. Display image in Gradio
9. Unload model to free VRAM

**Models involved:** Flux.1-schnell NF4 (GPU, temporary), Ornith (resident for chat context)

## W5: Video Generation

**Trigger:** User submits video prompt in Media Gen tab.

**Steps:**
1. User enters prompt + selects model (Wan2.1-T2V-14B or Wan2.1-T2V-1.3B)
2. Supervisor classifies intent: "video_gen"
3. VRAM Monitor checks available memory (~10.5 GB for 14B, ~4 GB for 1.3B)
4. Unload UI-TARS if loaded (cannot coexist with Wan2.1-T2V-14B)
5. Load Wan2.1-T2V-14B NF4 via diffusers (UMT5-XXL on CPU)
6. Generate video frames
7. Encode to MP4
8. Save video to output directory
9. Display video in Gradio
10. Unload model to free VRAM

**Models involved:** Wan2.1-T2V-14B NF4 or Wan2.1-T2V-1.3B NF4

## W6: WebUI Development

**Trigger:** User submits UI/component description in WebUI Dev tab.

**Steps:**
1. User enters description + selects framework (React/Vue/HTML/Tailwind/etc.)
2. Supervisor classifies intent: "webui_dev"
3. VRAM Monitor checks Qwen2.5-Coder-14B availability
4. Load Qwen2.5-Coder-14B Q4_K_M if not running
5. RAG search against component library / design system (if applicable)
6. Assemble context prompt with framework specs, design tokens, best practices
7. Send to Qwen2.5-Coder-14B (port 8084)
8. Stream generated code to Gradio Code block
9. Optionally render preview in embedded iframe
10. Save conversation to persistence layer
11. Return code + optional preview to user

**Models involved:** Qwen2.5-Coder-14B (port 8084), Kokoro-82M (optional TTS), Whisper-tiny (optional STT), pgvector (RAG for code snippets/component library)

---

# 7. Interface Layer — Gradio 6-Tab UI

## 7.1 General Settings

| Setting | Value |
|---------|-------|
| Host | `127.0.0.1` |
| Port | `7860` |
| Authentication | Simple username/password |
| Access | Localhost + from this Mac (LAN) |
| Theme | x-nch.com |
| Public sharing | Disabled (`share=False`) |

## 7.2 6-Tab Layout

| Tab | Route To | Model | Purpose |
|-----|----------|-------|---------|
| **1. Chat** | Ornith (port 8080) | Ornith-1.5-9B | Chat, RAG, long context, audio |
| **2. Computer Use** | UI-TARS (port 8081) | UI-TARS-1.5-7B | Screenshot → action |
| **3. Security Research** | Security (port 8082) | Qwen2.5-7B-abliterated | Security Q&A, code analysis |
| **4. Media Gen** | Diffusers (local) | Flux.1-schnell / Wan2.1-T2V-14B | Image/video generation |
| **5. WebUI Dev** | Qwen2.5-Coder-14B (port 8084) | Qwen2.5-Coder-14B | HTML/CSS/JS, React/Vue components |
| **6. Settings** | All models | Orchestrator | Load/unload, thresholds, stats |

## 7.3 UI Components by Tab

### Tab 1: Chat (Ornith)
- `gr.Chatbot()` — conversation history (persisted)
- `gr.Textbox()` — user message
- `gr.File()` — upload ALL file types (RAG ingestion)
- `gr.Audio(sources=["microphone"], type="filepath")` — voice input
- `gr.Audio()` — spoken response (click to play, not auto)
- `gr.Slider()` — context length (1K–128K)
- `gr.Checkbox()` — enable thinking mode
- `gr.Textbox()` — RAG sources/citations

### Tab 2: Computer Use (UI-TARS)
- `gr.Image()` — upload screenshot
- `gr.Textbox()` — task description
- `gr.Dropdown()` — action type (click/type/scroll/hotkey)
- `gr.JSON()` — structured action output
- `gr.Textbox()` — reasoning/explanation

### Tab 3: Security Research (Qwen2.5-7B-abliterated)
- `gr.Chatbot()` — conversation history (persisted)
- `gr.Textbox()` — security query
- `gr.File()` — upload code/documents (ALL types)
- `gr.Checkbox()` — abliterated mode (no refusals)
- `gr.Chatbot()` — security analysis response

### Tab 4: Media Gen (Flux / Wan2.1 Load/Unload)
- `gr.Textbox()` — generation prompt
- `gr.Dropdown()` — model selection (Flux.1-schnell / Wan2.1-T2V-14B / CogVideoX-2B)
- `gr.Slider()` — steps, guidance scale
- `gr.Button()` — Load Model
- `gr.Button()` — Unload Model
- `gr.Image()` — generated image output
- `gr.Video()` — generated video output
- `gr.Textbox()` — status (Loaded / Generating / Unloaded / Error)

### Tab 5: WebUI Dev (Qwen2.5-Coder-14B)
- `gr.Textbox()` — UI description / requirements
- `gr.Dropdown()` — framework selection (React, Vue, Svelte, HTML/CSS/JS, Tailwind, Bootstrap)
- `gr.Dropdown()` — component type (dashboard, landing page, form, table, modal, navbar, card, sidebar)
- `gr.Textbox()` — color scheme / design tokens
- `gr.File()` — upload existing code or design specs
- `gr.Code()` — generated code output (with syntax highlighting)
- `gr.HTML()` — live preview of generated HTML
- `gr.Button()` — Copy to clipboard
- `gr.Button()` — Download as files
- `gr.Button()` — Preview in new tab

### Tab 6: Settings (Orchestrator)
- `gr.Dropdown()` — select model to load/unload
- `gr.Slider()` — context length thresholds
- `gr.Button()` — Start/Stop model servers
- `gr.Button()` — Clear conversation history
- `gr.Button()` — Purge RAG vector store
- `gr.JSON()` — model status (Loaded/Unloaded, VRAM usage, Context size)
- `gr.Textbox()` — system logs
- `gr.Dataframe()` — KV cache stats per model

## 7.4 Audio Pipeline

### STT (Speech → Text) — CPU
```
User speaks into microphone
→ gr.Audio captures WAV file
→ Python sends file to Whisper-tiny (CPU)
→ Whisper-tiny returns text transcript
→ Text sent to target model
```

### TTS (Text → Speech) — CPU, Click to Play
```
Model generates text response
→ User clicks play button
→ Python sends text to Kokoro-82M (CPU)
→ Kokoro-82M generates WAV audio
→ gr.Audio plays the WAV
```

## 7.5 REST API (Secondary)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/chat` | POST | Send message to active model |
| `/computer-use` | POST | Screenshot + task → action |
| `/security-query` | POST | Security analysis |
| `/generate-image` | POST | Image generation |
| `/generate-video` | POST | Video generation |
| `/generate-webui` | POST | Web UI / code generation |
| `/stack/switch` | POST | Manual stack switch |
| `/stack/status` | GET | Current stack and model status |
| `/vram/status` | GET | Real-time VRAM usage |
| `/conversation/{id}` | GET | Retrieve conversation history |
| `/rag/ingest` | POST | Ingest document to vector store |
| `/rag/query` | POST | Semantic search in vector store |

**Authentication:** Same auth as Gradio (username/password or token). Default bind `127.0.0.1`; LAN access requires explicit opt-in, strong auth, and no public sharing. Apply file-type/size limits and sandbox parsing/preview for uploads.

## 7.6 CLI Agent (Tertiary)

```bash
# Chat
xnch-chat --message "Hello" --stack 1 --context 8192

# Computer use
xnch-computer-use --screenshot screen.png --task "Click submit"

# Security query
xnch-security --query "Check for SQL injection" --file code.py

# Image generation
xnch-gen-image --prompt "Cyberpunk city" --model flux-schnell

# WebUI / Code generation
xnch-llm webui "Create a dashboard with dark mode" --framework react --component dashboard --output ./my-dashboard/

# Stack switch
xnch-stack switch --stack 2

# Status
xnch-stack status
xnch-stack vram
```

---

# 8. Auto Stack Switch Mechanism

## 8.1 Switch Triggers (Manual Confirmation Required)

| Trigger | Condition | Action |
|---------|-----------|--------|
| Intent Change | User switches from chat to computer-use | Propose Stack 1/4 (UI-TARS) |
| Context Overflow | Conversation exceeds current model's context | Propose Stack 3 (Qwen3-14B, 128K) |
| VRAM Pressure | VRAM usage > 90% | Propose unloading non-essential models |
| Media Request | User requests image/video | Propose Stack 4 + load gen model |
| WebUI Request | User requests code/UI generation | Propose Stack 5 (Qwen2.5-Coder-14B) |
| Security Query | User asks security-specific question | Propose Stack 2 (Security-7B) |
| Idle Timeout | No activity for configurable timeout | Unload non-essential models |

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
2. Identify models to unload. Preserve a model only when it remains resident in the target stack/state (Ornith in Stack 1/2/4 states where resident; no implicit preservation in Stack 3/5).
3. For each model to unload:
   - Send shutdown signal to llama-server process
   - Wait for process termination (max 10 seconds)
   - Run `torch.cuda.empty_cache()` for diffusers models
   - Update model status to "stopped"
4. Verify VRAM freed (poll nvidia-smi)
5. Load target stack models:
   - Start llama-server for LLM models
   - Load diffusers pipeline for gen models
6. Restore conversation state for target stack
7. Return success/failure to orchestrator

## 8.4 Auto-Unload Timeouts

| Model | Idle Timeout | Rationale |
|-------|-------------|-----------|
| Ornith-1.5-9B | Never (resident) | Core chat model, always available |
| UI-TARS-7B | 10 minutes | Computer use is intermittent |
| Security-7B | 15 minutes | Security sessions may be longer |
| Flux.1-schnell | 5 minutes | Heavy VRAM (7.8 GB); free quickly |
| Wan2.1-T2V-14B | 5 minutes | Heaviest VRAM (10.5 GB); free immediately |
| Qwen2.5-Coder-14B | 10 minutes | Code generation sessions may be longer |

---

# 9. RAG Setup Plan

## 9.0 Required RAG Models (pin exact versions/licenses)

| Component | Default | Size/Runtime | Notes |
|-----------|---------|--------------|-------|
| Text embedding | `BAAI/bge-small-en-v1.5` | ~133M, CPU/GPU optional | 384-dim; pin revision and license |
| Image/text multimodal embedding | `openai/clip-vit-base-patch32` or equivalent local CLIP | ~600M, GPU preferred | 512-dim; pin revision |
| Reranker | `cross-encoder/ms-marco-MiniLM-L-6-v2` (or better, measure latency) | CPU/GPU optional | Required for merged BGE+CLIP results |
| PDF/parser tooling | `pypdf`/`pdfplumber`/`unstructured` (selected by build) | CPU | Enforce MIME allowlist, max size, sandbox |

> Implementation must record model IDs, revisions, licenses, and checksums in `config/rag.yaml`/lockfile.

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
6. Context assembled → sent to LLM

## 9.3 pgvector Schema

```sql
CREATE TABLE rag_documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content TEXT,
    doc_type TEXT,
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
CREATE INDEX ON rag_documents (source_path);
```

## 9.4 Chunk Sizes

| Content Type | Chunk Size | Overlap |
|--------------|-----------|---------|
| General text | 512 chars | 100 chars |
| Code (.py, .js, .html, .css) | 1000 chars | 200 chars |
| PDF documents | 512 chars | 100 chars |
| Video frame captions | 256 chars | 50 chars |

## 9.5 Video Frame Extraction

**Method:** Scene-change detection using ffmpeg (`select='gt(scene,0.3)'`)

**Why:** More efficient than fixed fps; captures scene transitions for better video understanding.

## 9.6 Ingestion & Retrieval Controls

- **MIME allowlist & size limits**: explicitly configure allowed file types; reject unknown/binary executables; set max upload size and page/frame limits.
- **Sandboxing**: parse uploads in isolated worker; never execute uploaded code/docs.
- **Lifecycle**: support dedupe by content hash, update/delete by `doc_id`, and provenance (source path, page/timestamp, chunk index).
- **Prompt-injection defense**: treat retrieved content as untrusted data; strip/label citations; do not let RAG text override system/tool policies.
- **Evaluation**: track hit@k/MRR, citation accuracy, and latency before sign-off.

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

**Persistence:** SQLite database at `${DATA_DIR}/conversations.db` (default `./data/conversations.db`). Avoid hardcoded user paths.

**Auto-save:** After each turn  
**Auto-load:** On session start (stack-specific)  
**Retention:** Configurable (default: 30 days)

---

# 11. Error Handling & Fallbacks

| Error | Detection | Fallback |
|-------|-----------|----------|
| CUDA OOM | llama-server error / nvidia-smi check | Unload non-essential model, reduce context, retry |
| Model load failure | Process exit code ≠ 0 | Alert user, suggest alternative stack |
| VRAM > 95% | VRAM Monitor alert | Auto-unload gen model, reduce Ornith context |
| RAG empty result | pgvector returns 0 rows | Proceed without RAG context, inform user |
| Audio input failure | Whisper-tiny error | Fall back to text-only input |
| TTS failure | Kokoro-82M error | Return text-only, log error |
| Stack switch timeout | Process doesn't terminate in 10s | Force kill process, retry load |

---

# 12. Installation Order

> **Repo gap note**: this repo currently contains docs only. Before claiming build-ready, add implementation artifacts (`app/`, `config/`, `scripts/`, `db/`, dependency lock, tests).

## Phase 1: System Preparation

```bash
# Verify GPU
nvidia-smi

# Verify CPU RAM
free -h

# Verify pgvector is running
psql -c "SELECT extname FROM pg_extension WHERE extname='pgvector';"
```

## Phase 2: Build llama.cpp with CUDA

```bash
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make LLAMA_CUDA=1
```

Verify `llama-server` binary works with `--ngl 99` (full GPU offload).

## Phase 3: Python Environment

```bash
python3 -m venv ~/llm-stack-venv
source ~/llm-stack-venv/bin/activate
pip install gradio requests torch diffusers transformers bitsandbytes soundfile kokoro whisper psycopg2-binary
```

## Phase 4: Download Model Weights

Store in `${MODEL_DIR}` (default `./models/`):
- Ornith-1.5-9B Q4_K_M GGUF (~5.8 GB)
- Qwen3-14B Q4_K_M GGUF (~9 GB)
- Qwen2.5-Coder-14B Q4_K_M GGUF (~9 GB)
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
# Canonical runtime config shape. Paths/ports/bind are env-overridable.
env:
  MODEL_DIR: ${MODEL_DIR:-./models}
  DATA_DIR: ${DATA_DIR:-./data}
  BIND_HOST: ${BIND_HOST:-127.0.0.1}
  GRADIO_PORT: ${GRADIO_PORT:-7860}
  AUTH_REQUIRED: true

models:
  ornith:
    path: ${MODEL_DIR}/Ornith-1.5-9B-Q4_K_M.gguf
    port: 8080
    ctx: 131072
    ngl: 99
    kvq: q4_0
    offload_kvq: true

  uitars:
    path: ${MODEL_DIR}/UI-TARS-1.5-7B-q4_k.gguf
    mmproj: ${MODEL_DIR}/UI-TARS-1.5-7B-mmproj.gguf
    port: 8081
    ctx: 8192
    ngl: 99

  security:
    path: ${MODEL_DIR}/Qwen2.5-7B-Instruct-abliterated-Q4_K_M.gguf
    port: 8082
    ctx: 131072
    kv_type_k: q4_0
    kv_type_v: q4_0

  qwen3_14b:
    path: ${MODEL_DIR}/Qwen3-14B-Q4_K_M.gguf
    port: 8083
    ctx: 131072
    # Verify RoPE/YaRN flags against the exact GGUF metadata before enabling:
    # rope_scaling: yarn
    # rope_scale: 4
    # yarn_orig_ctx: 32768

  qwen25_coder_14b:
    path: ${MODEL_DIR}/Qwen2.5-Coder-14B-Q4_K_M.gguf
    port: 8084
    ctx: 131072
    kv_type_k: q4_0
    kv_type_v: q4_0

# Stacks are mutually exclusive at runtime; port reuse across stacks is allowed only when the previous stack is fully stopped.
```

---

# 14. Usage Workflows

## Workflow 1: Chat with Document RAG (Stack 1 or 4)

1. Open Gradio at `http://127.0.0.1:7860`
2. Go to **Chat** tab
3. Upload a PDF or text file
4. Type your question
5. Model responds with cited sources
6. Optionally click audio output to hear response

## Workflow 2: Computer Use Automation (Stack 1, 2, or 4)

1. Go to **Computer Use** tab
2. Upload a screenshot of your desktop
3. Type task: "Click the submit button"
4. Model returns JSON: `{"action": "click", "x": 150, "y": 300}`
5. Execute action manually or via automation script

## Workflow 3: Security Research (Stack 1 or 2)

1. Go to **Security Research** tab
2. Upload code or configuration file
3. Type security question: "Is there an SQL injection vulnerability?"
4. Model analyzes and returns findings with remediation steps

## Workflow 4: Image Generation (Stack 4)

1. Go to **Media Gen** tab
2. Select model: Flux.1-schnell
3. Type prompt: "A cyberpunk cityscape at night"
4. Click **Load Model** (wait for VRAM allocation)
5. Click **Generate**
6. View result
7. Click **Unload Model** before switching to video

## Workflow 5: Video Generation (Stack 4)

1. Go to **Media Gen** tab
2. Select model: Wan2.1-T2V-14B
3. Type prompt: "A drone flying over a forest"
4. Click **Load Model** (ensure UI-TARS is unloaded first)
5. Click **Generate**
6. View result
7. Click **Unload Model**

## Workflow 6: WebUI Development (Stack 5)

1. Go to **WebUI Dev** tab
2. Select framework: React, Vue, HTML/CSS/JS, Tailwind, Bootstrap
3. Select component type: dashboard, landing page, form, table, modal, etc.
4. Type your UI description: "A dark mode dashboard with data table"
5. Click **Generate Code**
6. View generated code in code block
7. Click **Preview** to see live rendering
8. Click **Download** to save as project files

---

# 15. Troubleshooting

| Issue | Likely Cause | Fix |
|-------|-------------|-----|
| CUDA OOM | Too many models resident | Unload unused models; reduce context |
| Slow generation | GPU contention | Run one model at a time; reduce batch size |
| Whisper-tiny not transcribing | Audio format issue | Ensure WAV format, 16kHz |
| Flux/Wan2.1 fails to load | T5-XXL on GPU | Use `enable_model_cpu_offload()` or precompute embeddings on CPU |
| Qwen2.5-Coder-14B fails | Q4_K_M too large for context | Reduce context, enable KV offload to CPU |
| Gradio won't start | Port 7860 in use | Change `GRADIO_PORT` or kill existing process |
| Conversation history lost | Persistence path missing | Create `${DATA_DIR}` (default `./data/`) and ensure write permissions |

---

# 16. Safety & Compliance

## Network & API Hardening

- Bind Gradio/REST to `127.0.0.1` by default; LAN exposure is explicit opt-in only.
- Require auth on all UI/API endpoints; no unauthenticated REST on LAN.
- Disable public sharing/tunnels by default; log auth failures and admin actions.
- Enforce upload MIME allowlist, max size, parser sandboxing, and quarantine for failures.

## Abliterated Security Model

The Qwen2.5-7B-abliterated model has had refusal mechanisms removed. **Use only on systems you own or have explicit written authorization to test** (red teaming, bug bounty, authorized research). Do not use to generate exploits for unauthorized targets.

## Data Privacy

- All processing is local by default (no data sent to external APIs unless explicitly configured).
- Conversation history stored locally; define retention, deletion, and backup policy.
- Uploaded files processed locally; not transmitted externally.
- Redact secrets/tokens from logs; avoid storing raw credentials in config.

## Hardware Safety

- Monitor GPU temperature during long generation sessions
- Ensure adequate ventilation for sustained RTX 3090 load
- VRAM over-allocation can cause system instability; respect the 3 GB headroom reserve

---

# Implementation Readiness

## Spec status
- ✅ 5-stack architecture, agent roles, workflows, UI/API surface, RAG shape, and safety constraints documented.
- ⚠️ VRAM figures are estimates until measured on target hardware/runtime.
- ⚠️ No executable implementation artifacts in repo yet.

## Required before build sign-off
- [ ] Add implementation skeleton: `app/`, `config/`, `scripts/`, `db/migrations/`, dependency lock, smoke tests.
- [ ] Validate VRAM peaks (load, generate, switch, 2-user Stack 1 worst case) with >=3 GB headroom for supported states.
- [ ] Pin model IDs/revisions/licenses/checksums, including RAG embedding/reranker models.
- [ ] Enforce auth/bind defaults across Gradio + REST; document LAN opt-in.
- [ ] Add observability: VRAM/latency/error logs, health checks, process supervision, rollback.

**Verdict:** Spec ready for implementation work; **not build-complete**.

---

**End of document.**
