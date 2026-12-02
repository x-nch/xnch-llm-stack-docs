# Agent Model Workflow (5 stacks)

```mermaid
flowchart LR
    U[User] --> G[Gradio 6-tab UI]
    G --> S[Supervisor]
    S --> IC[Intent Classifier]
    S --> CA[Context Analyzer]
    S --> VM[VRAM Monitor]
    S --> SC[Switch Controller]

    IC --> W1[W1 Chat/RAG]
    IC --> W2[W2 Computer Use]
    IC --> W3[W3 Security]
    IC --> W4[W4 Image]
    IC --> W5[W5 Video]
    IC --> W6[W6 WebUI Dev]

    W1 --> M1[Ornith/Qwen3-14B]
    W2 --> M2[UI-TARS]
    W3 --> M3[Security-7B]
    W4 --> M4[Flux NF4]
    W5 --> M5[Wan NF4]
    W6 --> M6[Qwen2.5-Coder-14B]

    VM --> SC
    CA --> W1
    CA --> W6
    SC --> M1
    SC --> M2
    SC --> M3
    SC --> M4
    SC --> M5
    SC --> M6
```
