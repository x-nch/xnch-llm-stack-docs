# Auto Stack Switch Mechanism

```mermaid
flowchart TD
    A[User Request] --> B[Intent Classifier]
    B --> C{Intent Type}

    C -->|general_chat| D[Context Analyzer]
    C -->|computer_use| E[VRAM Monitor]
    C -->|security_research| E
    C -->|image_gen| E
    C -->|video_gen| E

    D --> F{Context Length}
    F -->|>64K| G[Propose Stack 3: Qwen3-14B]
    F -->|<=64K| H[Propose Stack 1: Ornith]

    E --> I{Current Stack}
    I -->|Stack 1| J{UI-TARS loaded?}
    I -->|Stack 2| K{Security loaded?}
    I -->|Stack 3| L{Qwen3-14B loaded?}
    I -->|Stack 4| M{Gen model loaded?}

    J -->|Yes| N[Keep UI-TARS]
    J -->|No| O[Load UI-TARS]

    K -->|Yes| P[Keep Security]
    K -->|No| Q[Load Security-7B]

    L -->|Yes| R[Keep Qwen3-14B]
    L -->|No| S[Load Qwen3-14B]

    M -->|Yes| T[Keep gen model]
    M -->|No| U[Load requested gen model]

    G --> V[VRAM Monitor Check]
    H --> V
    N --> V
    O --> V
    P --> V
    Q --> V
    R --> V
    S --> V
    T --> V
    U --> V

    V --> W{Available VRAM?}
    W -->|Yes| X[Propose Switch to User]
    W -->|No| Y[Unload non-essential model]
    Y --> V

    X --> Z[Confirmation Dialog]
    Z -->|Confirm| AA[Execute Switch]
    Z -->|Cancel| AB[Stay on current stack]

    AA --> AC[Save conversation state]
    AC --> AD[Unload old models]
    AD --> AE[Load new models]
    AE --> AF[Restore conversation]
    AF --> AG[Process request]

    AB --> AG

    classDef trigger fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef decision fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef action fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    classDef confirm fill:#f3e5f5,stroke:#4a148c,stroke-width:2px

    class A trigger
    class B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,AA,AC,AD,AE,AF,AG decision
    class Z confirm
```
