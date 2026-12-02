> **ARCHIVED / SUPERSEDED**: Retained for history only. **Canonical spec:** [`llm-stack-complete-plan.md`](./llm-stack-complete-plan.md). This v1.0 file reflects an older 4-stack draft and contains unresolved confirmation items; do not implement from it.

# LLM Stack Documentation — RTX 3090 (24 GB VRAM, 48 GB CPU RAM)

**Version:** 1.0 — Final (Archived)
**Hardware:** NVIDIA RTX 3090 (~22 GB usable VRAM after driver reservation)  
**System RAM:** 48 GB  
**Constraint:** ~3 GB headroom reserve per stack (~19 GB available for weights + KV + overhead)  
**Mode:** Reference only

---

# Table of Contents

1. [Hardware Assumptions](#hardware-assumptions)
2. [VRAM Math Primer](#vram-math-primer)
3. [Stack 1 — All-in-One Chat + GUI + Security (2 Users Concurrent)](#stack-1)
4. [Stack 2 — Max Security Context (1 User)](#stack-2)
5. [Stack 3 — Thinking Model Only Qwen3-14B (1 User, No UI-TARS)](#stack-3)
6. [Stack 4 — Ornith Resident + UI-TARS + Gen Models Load/Unload (1 User)](#stack-4)
7. [Cross-Stack Model Inventory](#cross-stack-model-inventory)
8. [llama.cpp Flag Reference](#llama-cpp-flag-reference)
9. [diffusers Load/Unload Workflow](#diffusers-load-unload-workflow)
10. [Critical Constraints & Warnings](#critical-constraints--warnings)
11. [Open Confirmation Items](#open-confirmation-items)

---

# Hardware Assumptions <a name="hardware-assumptions"></a>

| Item | Value |
|------|-------|
| GPU | NVIDIA RTX 3090, 24 GB GDDR6X |
| Usable VRAM | ~22 GB (after driver/display reservation) |
| Headroom reserve | 3 GB (per stack requirement) |
| Budget for weights + KV + overhead | ~19 GB |
| System RAM | 48 GB |
| OS | Linux (confirmed) |
| CPU audio models | Kokoro-82M (TTS), Whisper-tiny (STT) — 0 GB VRAM |

---

# VRAM Math Primer <a name="vram-math-primer"></a>

## Weight Sizes (Q4_K_M GGUF)

| Model | Params | Q4_K_M GGUF | Source |
|-------|--------|-------------|--------|
| Ornith-1.5-9B | ~9.65B | ~5.78–5.91 GB | `bartowski/Ornith-1.5-9B-GGUF` |
| Qwen2.5-7B / UI-TARS-7B / Security-7B | ~7.2B | ~4.68–4.78 GB | `bartowski/`, `mradermacher/` |
| Qwen3-14B | ~14B | ~9 GB | `bartowski/Qwen3-14B-GGUF` |
| Qwen3-32B | ~32.76B | ~19.76 GB | `Qwen/Qwen3-32B-GGUF` (does NOT fit with 3 GB headroom) |

## KV Cache per Token (q4_0 quantized)

| Model | Architecture | KV/token (q4_0) | 8K KV | 16K KV | 32K KV | 64K KV | 128K KV |
|-------|-------------|-----------------|-------|--------|--------|--------|---------|
| Ornith-1.5-9B | Qwen3.5 (36L, 8 KV heads, hd 128) | ~36 KB | 0.47 GB | 0.94 GB | 1.88 GB | 3.76 GB | 7.52 GB |
| Qwen2.5-7B | Qwen2.5 (28L, 4 KV heads, hd 128) | ~14 KB | 0.11 GB | 0.23 GB | 0.47 GB | 0.94 GB | 1.88 GB |
| Qwen3-14B | Qwen3 (40L, 8 KV heads, hd 128) | ~20 KB | 0.16 GB | 0.32 GB | 0.64 GB | 1.28 GB | 2.56 GB |
| UI-TARS-7B | Qwen2.5-VL (28L, 4 KV heads, hd 128) | ~14 KB | 0.11 GB | 0.23 GB | 0.47 GB | 0.94 GB | 1.88 GB |

**KV cache scales linearly with context.** At fp16 (not quantized), KV sizes are ~4× larger.

## Headroom Rule

```
usable_VRAM = weights + overhead + headroom + KV_cache
context_max = (usable_VRAM − weights − overhead − headroom) / KV_per_token
```

Every 1 GB of headroom reserve costs ~4K–28K tokens of context depending on model size and KV quantization.

---

# Stack 1 — All-in-One: Chat + GUI + Security <a name="stack-1"></a>

**Users:** 2 concurrent  
**Best for:** General chat, computer-use automation, security research, all in one stack  
**Headroom target:** ~3 GB

## Models

| Role | Model | HF Repo | Format | Context | VRAM |
|------|-------|---------|--------|---------|------|
| Chat / RAG / VLM | Ornith-1.5-9B | `bartowski/Ornith-1.5-9B-GGUF` | Q4_K_M GGUF | 64K GPU → 256K CPU offload | ~5.8 GB weights + ~2.4 GB KV (1 user resident) |
| Computer Use / GUI | UI-TARS-1.5-7B | `Mungert/UI-TARS-1.5-7B-GGUF` | Q4_K_M GGUF + mmproj | 8K per user | ~4.8 GB weights + ~0.2 GB KV ×2 users |
| Security Research | Qwen2.5-7B-Instruct-abliterated | `mradermacher/Qwen2.5-7B-Instruct-abliterated-i1-GGUF` | Q4_K_M GGUF | 8K per user | ~4.7 GB weights + ~0.5 GB KV ×2 users |
| TTS | Kokoro-82M | `hexgrad/Kokoro-82M` | CPU | — | 0 VRAM |
| STT | Whisper-tiny | `openai/whisper-tiny` | CPU | — | 0 VRAM |

## VRAM Math (2 users, Ornith 1× resident at a time — per-user KV isolation)

| Component | VRAM |
|-----------|------|
| Ornith-1.5-9B Q4_K_M weights | 5.8 GB |
| UI-TARS-1.5-7B Q4_K_M weights | 4.8 GB |
| Security Qwen2.5-7B-abliterated Q4_K_M weights | 4.7 GB |
| **Subtotal: model weights** | **15.3 GB** |
| Ornith KV: 1 user × 64K q4_0 | 2.4 GB |
| UI-TARS KV: 2 users × 8K q4_0 | 0.2 GB |
| Security KV: 2 users × 8K q4_0 | 0.5 GB |
| **Subtotal: GPU-resident KV** | **3.1 GB** |
| **Weights + KV (model footprint)** | **18.4 GB** |
| CUDA/runtime overhead (3 server processes) | 1.0–1.5 GB |
| **Total incl. overhead** | **~19.4–19.9 GB** |
| **Headroom (22 GB usable)** | **~2.1–2.6 GB** |

**Safer config (restores ~3 GB headroom):** Cap UI-TARS and Security at **8K per user** (already specified), Ornith at **64K GPU default**.
- Revised total: **~18.3 GB** → Headroom ~3.7 GB ✓

## llama.cpp Flags

### Ornith-1.5-9B (port 8080, always resident)
```
-m Ornith-1.5-9B-Q4_K_M.gguf -c 131072 -ngl 99 -kvq q4_0 --offload-kvq -b 512 --port 8080
```
- `-c 131072` = 128K max context
- `-kvq q4_0 --offload-kvq` = 4-bit KV cache, offload beyond GPU capacity to CPU RAM
- Ornith GPU default: 64K; CPU offload handles 64K–256K

### UI-TARS-1.5-7B (port 8081, always resident)
```
-m UI-TARS-1.5-7B-q4_k.gguf --mmproj UI-TARS-1.5-7B-mmproj.gguf -c 8192 -ngl 99 -kvq q4_0 -b 512 --port 8081
```
- 8K context max per user
- Images inflate KV fast; keep context low for image-heavy GUI tasks

### Security Qwen2.5-7B-abliterated (port 8082, hybrid load-unload)
```
-m Qwen2.5-7B-Instruct-abliterated-Q4_K_M.gguf -c 32768 -ngl 99 -kvq q4_0 -b 512 --port 8082
```
- 8K per user in concurrent Stack 1 mode
- Load only when security research needed; unload to free ~4.7 GB VRAM

## Audio (CPU, 0 VRAM)
- Kokoro-82M TTS: ~0.16 GB RAM, Apache 2.0, 24 kHz output
- Whisper-tiny STT: ~0.08 GB RAM, multilingual, WER 7.54% clean

## Pros
- All three roles (chat, GUI automation, security research) available concurrently
- 2 users can use different models simultaneously (cross-model parallelism)
- Ornith handles long context (up to 256K with CPU offload)

## Cons
- Tight VRAM budget; Ornith capped at 64K GPU default
- UI-TARS and Security capped at 8K per user in concurrent mode
- All three models share one RTX 3090; concurrent generation slows each by ~30–50%

---

# Stack 2 — Max Security Context <a name="stack-2"></a>

**Users:** 1  
**Best for:** Security research with maximum context window, secondary chat/GUI  
**Headroom target:** ~3 GB

## Models

| Role | Model | HF Repo | Format | Context | VRAM |
|------|-------|---------|--------|---------|------|
| Security Research | Qwen2.5-7B-Instruct-abliterated | `mradermacher/Qwen2.5-7B-Instruct-abliterated-i1-GGUF` | Q4_K_M GGUF | **128K GPU** | ~4.7 GB weights + ~1.9 GB KV (q4_0) |
| Computer Use / GUI | UI-TARS-1.5-7B | `Mungert/UI-TARS-1.5-7B-GGUF` | Q4_K_M GGUF + mmproj | 8K GPU | ~4.8 GB weights + ~0.1 GB KV |
| Chat / RAG / VLM | Ornith-1.5-9B | `bartowski/Ornith-1.5-9B-GGUF` | Q4_K_M GGUF | 16–32K GPU | ~5.8 GB weights + ~0.6 GB KV |
| TTS / STT | Kokoro-82M / Whisper-tiny | CPU | — | 0 VRAM | |

## VRAM Math (1 user)

| Component | VRAM |
|-----------|------|
| Security Qwen2.5-7B-abliterated Q4_K_M weights | 4.7 GB |
| UI-TARS-1.5-7B Q4_K_M weights | 4.8 GB |
| Ornith-1.5-9B Q4_K_M weights | 5.8 GB |
| **Subtotal: model weights** | **15.3 GB** |
| Security KV: 128K q4_0 | 1.9 GB |
| UI-TARS KV: 8K q4_0 | 0.1 GB |
| Ornith KV: 16K q4_0 | 0.6 GB |
| **Subtotal: GPU-resident KV** | **2.6 GB** |
| **Weights + KV (model footprint)** | **17.9 GB** |
| CUDA/runtime overhead | 1.0–1.5 GB |
| **Total incl. overhead** | **~19.0–19.5 GB** |
| **Headroom** | **~2.5–3 GB** ✓ |

## Critical Requirement

**Security KV cache must be q4_0 quantized** (`--cache-type-k q4_0 --cache-type-v q4_0`).
- fp16 KV at 128K = 7.5 GB — will NOT fit with other models.
- q4_0 KV at 128K = 1.9 GB — fits.

## llama.cpp Flags

### Security Model (port 8080)
```
-m Qwen2.5-7B-Instruct-abliterated-Q4_K_M.gguf -c 131072 -ngl 99 --cache-type-k q4_0 --cache-type-v q4_0 -kvo -cram 4096 -b 512 --port 8080
```
- `-c 131072` = 128K max context
- `--cache-type-k q4_0 --cache-type-v q4_0` = 4-bit KV cache (required for 128K fit)

### UI-TARS-1.5-7B (port 8081)
```
-m UI-TARS-1.5-7B-q4_k.gguf --mmproj ... -c 8192 -ngl 99 -kvq q4_0 --port 8081
```

### Ornith-1.5-9B (port 8082)
```
-m Ornith-1.5-9B-Q4_K_M.gguf -c 32768 -ngl 99 -kvq q4_0 -b 512 --port 8082
```
- 16–32K context for Ornith in this stack

## Pros
- Security model gets full 128K context in GPU VRAM
- All three models resident simultaneously
- Single user gets dedicated resources

## Cons
- Ornith context limited to 16–32K (not 128K)
- UI-TARS limited to 8K
- No headroom for Ornith context expansion beyond 32K without CPU offload

---

# Stack 3 — Thinking Model Only Qwen3-14B <a name="stack-3"></a>

**Users:** 1  
**Best for:** Dedicated reasoning/thinking, maximum context, clean separation from GUI  
**Headroom target:** ~3 GB (actual: ~9.4 GB)  
**NO UI-TARS**

## Why Not 32B?

| Model | Q4 GGUF Size | Fits 19 GB Budget? | Remaining for KV + Headroom |
|-------|-------------|-------------------|------------------------------|
| Qwen3-32B Q4_K_M | ~19.76 GB | ❌ No (exceeds by 0.76 GB) | ~0 GB |
| DeepSeek-R1-Distill-Qwen-32B Q4_0 | ~18.71 GB | ⚠️ Barely | ~0.3 GB |
| Qwen2.5-32B Q4_K_M | ~19.85 GB | ❌ No | ~0 GB |
| **Qwen3-14B Q4_K_M** | **~9 GB** | **✅ Yes** | **~9 GB** |

Qwen3-32B KV at fp16 = 256 KB/token → 128K context = 32 GB KV alone (exceeds entire card). Native context ≠ achievable context on RTX 3090.

## Models

| Role | Model | HF Repo | Format | Context | VRAM |
|------|-------|---------|--------|---------|------|
| Thinking / Reasoning | Qwen3-14B | `bartowski/Qwen3-14B-GGUF` or `Qwen/Qwen3-14B-GGUF` | Q4_K_M GGUF | 128K GPU (native YaRN max) | ~9 GB weights + ~2.6 GB KV |
| TTS | Kokoro-82M | `hexgrad/Kokoro-82M` | CPU | — | 0 VRAM |
| STT | Whisper-tiny | `openai/whisper-tiny` | CPU | — | 0 VRAM |

## VRAM Math (1 user)

| Component | VRAM |
|-----------|------|
| Qwen3-14B Q4_K_M weights | ~9 GB |
| CUDA/runtime overhead | ~1 GB |
| KV cache room (128K q4_0) | ~2.6 GB |
| **Total** | **~12.6 GB** |
| **Headroom** | **~9.4 GB** ✓ |

## KV Cache Context Table (Qwen3-14B, q4_0, ~20 KB/token)

| Context | KV Cache | Total VRAM | Headroom |
|---------|----------|------------|----------|
| 64K | ~1.3 GB | ~11.3 GB | ~10.7 GB |
| 128K (native max) | ~2.6 GB | ~12.6 GB | ~9.4 GB |
| VRAM ceiling | ~9 GB | ~19 GB | ~3 GB |

## llama.cpp Flags (port 8080)
```
-m Qwen3-14B-Q4_K_M.gguf -c 131072 -ngl 99 --rope-scaling yarn --rope-scale 4 --cache-type-k q4_0 --cache-type-v q4_0 -kvo -cram 8192 -b 512 --port 8080
```

**Thinking control** (chat-template level, not llama.cpp flag):
- `enable_thinking=True`, temp=0.6, top_p=0.95, top_k=20 → reasoning mode
- `enable_thinking=False` (`/no_think`), temp=0.7 → non-thinking mode

## Pros
- Dedicated reasoning model with no resource competition
- Full 128K native context in GPU VRAM
- ~9.4 GB headroom — excellent stability margin
- Qwen3-14B has genuine thinking toggle

## Cons
- No GUI automation (no UI-TARS)
- No security-specific abliterated model (use Stack 1 or 2 for that)
- Single model only

---

# Stack 4 — Ornith Resident + UI-TARS + Gen Models Load/Unload <a name="stack-4"></a>

**Users:** 1  
**Best for:** Chat + computer-use automation + image/video generation  
**Headroom target:** ~3 GB  
**Architecture:** Ornith always resident; UI-TARS and gen models load/unload one at a time

## Models

| Role | Model | Format | Location | VRAM | State |
|------|-------|--------|----------|------|-------|
| LLM / Chat / RAG / VLM (resident) | Ornith-1.5-9B | Q4_K_M GGUF | GPU | ~5.8 GB weights + ~0.5 GB KV (16K) | Always resident |
| Computer Use / GUI (onload/offload) | UI-TARS-1.5-7B | Q4_K_M GGUF + mmproj | GPU | ~5.0 GB | Load/unload |
| Image Gen (onload/offload) | Flux.1-schnell | NF4 transformer | GPU (temp) | ~7.8 GB (T5-XXL on CPU) | Load/unload |
| Video Gen (onload/offload) | Wan2.1-T2V-14B | NF4 transformer | GPU (temp) | ~10.5 GB (UMT5-XXL on CPU) | Load/unload |
| TTS / STT | Kokoro-82M / Whisper-tiny | CPU | — | 0 VRAM | CPU |

## VRAM — Ornith + ONE onload model at a time

| Onload Model | VRAM | Total | Headroom | Feasible? |
|-------------|------|-------|----------|-----------|
| UI-TARS-7B | ~5.0 GB | ~11.3 GB | ~7.7 GB | ✅ |
| Flux.1-schnell NF4 | ~7.8 GB | ~14.1 GB | ~4.9 GB | ✅ |
| Wan2.1-T2V-1.3B NF4 | ~4.0 GB | ~10.3 GB | ~8.7 GB | ✅ |
| CogVideoX-2B NF4 | ~4.2 GB | ~10.5 GB | ~8.5 GB | ✅ |
| Wan2.1-T2V-14B NF4 | ~10.5 GB | ~16.8 GB | ~2.2 GB | ⚠️ Tight |

## Critical Rule

**UI-TARS and Wan2.1-T2V-14B NF4 must NEVER be resident simultaneously.**

| Combination | VRAM | Total | Feasible? |
|-------------|------|-------|-----------|
| UI-TARS (~5.0 GB) + Flux NF4 (~7.8 GB) | ~12.8 GB | ~18.7 GB | ✅ Barely (~1.3 GB headroom) |
| UI-TARS (~5.0 GB) + Wan2.1-T2V-14B NF4 (~10.5 GB) | ~15.5 GB | ~21.4 GB | ❌ No (exceeds ~19 GB budget) |
| Flux NF4 (~7.8 GB) + Wan2.1-T2V-14B NF4 (~10.5 GB) | ~18.3 GB | ~24.2 GB | ❌ No (exceeds 24 GB card) |

## Load/Unload Workflow

```
State 1: Chat / RAG
  Ornith resident only

State 2: Computer Use
  If gen model loaded: del pipe; torch.cuda.empty_cache(); gc.collect()
  Load UI-TARS on port 8081
  UI-TARS: screenshot → click/type/scroll actions
  Unload UI-TARS when done

State 3: Image Generation
  If UI-TARS loaded: stop/unload UI-TARS
  Load Flux.1-schnell NF4 via diffusers (T5-XXL on CPU)
  Generate image
  Unload: del pipe; torch.cuda.empty_cache(); gc.collect()

State 4: Video Generation
  If UI-TARS loaded: unload UI-TARS
  Load Wan2.1-T2V-14B NF4 via diffusers (UMT5-XXL on CPU)
  Generate video
  Unload: del pipe; torch.cuda.empty_cache(); gc.collect()
```

**Never:** UI-TARS + Wan2.1-T2V-14B resident simultaneously.

## llama.cpp Flags

### Ornith-1.5-9B (resident, port 8080)
```
-m Ornith-1.5-9B-Q4_K_M.gguf -c 16384 -ngl 99 -kvq q4_0 --offload-kvq -b 512 --port 8080
```
- 8K–16K GPU default, CPU offload to 64K+

### UI-TARS-1.5-7B (onload/offload, port 8081)
```
-m UI-TARS-1.5-7B-q4_k.gguf --mmproj UI-TARS-1.5-7B-mmproj.gguf -c 8192 -ngl 99 -kvq q4_0 -b 512 --port 8081
```

## diffusers Flags (Gen Model, one at a time)

- `torch_dtype=torch.float16` (3090 pre-Ampere — fp16 native, not bf16)
- **Flux NF4:** `BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4")` on transformer; T5-XXL on CPU (`enable_model_cpu_offload()` or precompute `prompt_embeds`)
- **Wan2.1-T2V-14B NF4:** NF4 quantization on transformer; UMT5-XXL on CPU
- `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`
- `del pipe; torch.cuda.empty_cache(); gc.collect()` before loading a different model

## Pros
- Ornith always available for chat/RAG
- UI-TARS available on demand for GUI automation
- Largest image model (Flux.1-schnell 12B) and largest video model (Wan2.1-T2V-14B 14B) fit individually
- ~5–9 GB headroom depending on gen model

## Cons
- UI-TARS and Wan2.1-T2V-14B cannot be resident simultaneously
- Loading/unloading models adds latency (seconds to tens of seconds)
- Gen model loading requires GPU memory reallocation

---

# Cross-Stack Model Inventory <a name="cross-stack-model-inventory"></a>

| Model | HF Repo | Format | Size | Stacks Used |
|-------|---------|--------|------|-------------|
| Ornith-1.5-9B Q4_K_M | `bartowski/Ornith-1.5-9B-GGUF` | Q4_K_M GGUF | ~5.8 GB | 1, 2, 4 |
| Qwen3-14B Q4_K_M | `bartowski/Qwen3-14B-GGUF` | Q4_K_M GGUF | ~9 GB | 3 |
| UI-TARS-1.5-7B Q4_K_M | `Mungert/UI-TARS-1.5-7B-GGUF` | Q4_K_M GGUF + mmproj | ~5.0 GB | 1, 2, 4 |
| Qwen2.5-7B-abliterated Q4_K_M | `mradermacher/Qwen2.5-7B-Instruct-abliterated-i1-GGUF` | Q4_K_M GGUF | ~4.7 GB | 1, 2 |
| Kokoro-82M | `hexgrad/Kokoro-82M` | CPU | ~0.16 GB | 1, 2, 3, 4 |
| Whisper-tiny | `openai/whisper-tiny` | CPU | ~0.08 GB | 1, 2, 3, 4 |
| Flux.1-schnell NF4 | `black-forest-labs/FLUX.1-schnell` | NF4 (diffusers) | ~7.8 GB GPU | 4 |
| Wan2.1-T2V-14B NF4 | `Wan-AI/Wan2.1-T2V-14B` | NF4 (diffusers) | ~10.5 GB GPU | 4 |

---

# llama.cpp Flag Reference <a name="llama-cpp-flag-reference"></a>

| Flag | Purpose | Example Value |
|------|---------|---------------|
| `-m` | Model path | `-m model-Q4_K_M.gguf` |
| `-c` | Context size (tokens) | `-c 131072` (128K) |
| `-ngl` | GPU layers offloaded | `-ngl 99` (all) |
| `-kvq` | KV cache quantization | `-kvq q4_0` |
| `--cache-type-k` | KV key cache type | `--cache-type-k q4_0` |
| `--cache-type-v` | KV value cache type | `--cache-type-v q4_0` |
| `-kvo` / `--kv-offload` | Offload KV cache to CPU RAM when GPU full | `-kvo` |
| `--offload-kvq` | Offload quantized KV to CPU (older builds) | `--offload-kvq` |
| `-cram` | Cap cache RAM in MiB | `-cram 8192` (8 GiB) |
| `-b` | Prompt batch size | `-b 512` |
| `--port` | Server port | `--port 8080` |
| `--mmproj` | Multimodal projector file (VLM) | `--mmproj mmproj.gguf` |
| `--rope-scaling` | RoPE scaling method | `--rope-scaling yarn` |
| `--rope-scale` | RoPE scale factor | `--rope-scale 4` |
| `--yarn-orig-ctx` | Original context for YaRN | `--yarn-orig-ctx 32768` |

---

# diffusers Load/Unload Workflow <a name="diffusers-load-unload-workflow"></a>

```python
import torch
import gc
from diffusers import DiffusionPipeline
from diffusers.utils import load_image

# Load generative model (ONE at a time)
pipe = DiffusionPipeline.from_pretrained(
    "black-forest-labs/FLUX.1-schnell",
    torch_dtype=torch.float16,
    quantization_config=BitsAndBytesConfig(
        load_in_4bit=True,
        bnb_4bit_compute_dtype=torch.float16,
        bnb_4bit_quant_type="nf4"
    ),
    low_cpu_mem_usage=True,
)
pipe.enable_model_cpu_offload()  # Keep T5-XXL on CPU

# Generate
image = pipe(prompt, guidance_scale=0.0, num_inference_steps=4).images[0]

# Unload before loading a different model
del pipe
torch.cuda.empty_cache()
gc.collect()
```

**Environment variable:**
```
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

---

# Critical Constraints & Warnings <a name="critical-constraints--warnings"></a>

| Constraint | Detail |
|------------|--------|
| **UI-TARS + Wan2.1-T2V-14B never simultaneous** | Combined ~15.5 GB + Ornith ~5.9 GB = ~21.4 GB, exceeds ~19 GB budget |
| **Ornith KV offload beyond 64K** | Use `--offload-kvq` or `--kv-offload`; CPU RAM handles overflow |
| **Security 128K requires q4_0 KV** | fp16 KV at 128K = 7.5 GB — will not fit |
| **No concurrent image + video gen** | Loading both gen models simultaneously with Ornith exceeds VRAM |
| **3090 is pre-Ampere** | Use fp16, not bf16, for native diffusers models |
| **Per-user KV isolation** | Each user conversation maintains independent KV cache |
| **Qwen3-32B does not fit** | 19.76 GB weights alone exceeds 19 GB budget with 3 GB headroom |

---

# Open Confirmation Items <a name="open-confirmation-items"></a>

1. **Stack 1:** Confirm Qwen2.5-7B-abliterated as security model? UI-TARS/Security at 8K per user?
2. **Stack 2:** Confirm Security at 128K GPU with q4_0 KV?
3. **Stack 3:** Confirm Qwen3-14B Q4_K_M (128K)?
4. **Stack 4:** Confirm UI-TARS + Wan2.1-T2V-14B never simultaneous? Flux.1-schnell NF4 image, Wan2.1-T2V-14B NF4 video?
5. **Gradio auth:** password or none for local Linux?
6. **Go ahead with implementation?**

---

**End of document. Ready for implementation upon confirmation.**
