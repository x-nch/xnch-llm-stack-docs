# Auto Stack Switch Mechanism (5 stacks)

```mermaid
flowchart TD
    A[User Request] --> B[Intent Classifier]
    B --> C{Intent Type}

    C -->|general_chat/reasoning| D[Context Analyzer]
    C -->|computer_use| E[VRAM Monitor]
    C -->|security_research| E
    C -->|image_gen| E
    C -->|video_gen| E
    C -->|webui_dev| E

    D --> F{Context/Reasoning}
    F -->|>64K or heavy reasoning| G[Propose Stack 3: Qwen3-14B]
    F -->|<=64K general| H[Propose Stack 1/4: Ornith]

    E --> I{Target}
    I -->|GUI| J[Stack 1/2/4 UI-TARS]
    I -->|Security| K[Stack 1/2 Security-7B]
    I -->|Image/Video| L[Stack 4 Gen model]
    I -->|WebUI Dev| M[Stack 5 Qwen2.5-Coder-14B]

    G --> V[VRAM Monitor Check]
    H --> V
    J --> V
    K --> V
    L --> V
    M --> V

    V --> W{Enough VRAM with reserve?}
    W -->|Yes| X[Propose switch to user]
    W -->|No| Y[Unload non-essential/conflicting model]
    Y --> V

    X --> Z[Confirmation Dialog]
    Z -->|Confirm| AA[Save state]
    AA --> AB[Unload old models]
    AB --> AC[Load target models]
    AC --> AD[Verify VRAM + health]
    AD --> AE[Restore state / process request]
    Z -->|Cancel| AE

    classDef trigger fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef decision fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef action fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    classDef confirm fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    class A trigger
    class B,C,D,E,F,G,H,I,J,K,L,M,V,W,X,Y,AA,AB,AC,AD,AE decision
    class Z confirm
```
