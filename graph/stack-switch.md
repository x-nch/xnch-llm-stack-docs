# Auto Stack Switch Mechanism

```mermaid
flowchart TD
    %% Trigger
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
    case B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,AA,AC,AD,AE,AF,AG decision
    class Z confirm
```

---

## Switch Transition Matrix

| From → To | Models to Unload | Models to Load | Est. Time |
|-----------|-----------------|----------------|-----------|
| Stack 1 → Stack 2 | UI-TARS | Security-7B | 5-10 sec |
| Stack 1 → Stack 3 | UI-TARS, Security | Qwen3-14B | 10-15 sec |
| Stack 1 → Stack 4 | UI-TARS, Security | Gen model | 5-20 sec |
| Stack 2 → Stack 1 | Security | UI-TARS, Ornith | 5-10 sec |
| Stack 2 → Stack 3 | Security, Ornith | Qwen3-14B | 10-15 sec |
| Stack 2 → Stack 4 | Security, Ornith | Gen model | 5-20 sec |
| Stack 3 → Stack 1 | Qwen3-14B | Ornith, UI-TARS, Security | 10-20 sec |
| Stack 3 → Stack 2 | Qwen3-14B | Security, UI-TARS, Ornith | 10-20 sec |
| Stack 3 → Stack 4 | Qwen3-14B | Ornith, Gen model | 10-20 sec |
| Stack 4 → Stack 1 | Gen model | UI-TARS, Security | 5-15 sec |
| Stack 4 → Stack 2 | Gen model | Security, Ornith, UI-TARS | 10-20 sec |
| Stack 4 → Stack 3 | Gen model, Ornith | Qwen3-14B | 10-15 sec |

---

## Forbidden Combinations (VRAM)

```mermaid
graph LR
    A[UI-TARS-7B<br/>~5.0 GB] -->|CANNOT| B[Wan2.1-T2V-14B<br/>~10.5 GB]
    B -->|CANNOT| C[Flux.1-schnell<br/>~7.8 GB]
    C -->|CANNOT| A
    
    D[Ornith-9B<br/>~5.8 GB]
    D -->|OK with| A
    D -->|OK with| C
    D -->|OK with| W[Wan2.1-T2V-1.3B<br/>~4.0 GB]
    
    style A fill:#ffebee,stroke:#b71c1c
    style B fill:#ffebee,stroke:#b71c1c
    style C fill:#ffebee,stroke:#b71c1c
    
    linkStyle 0 stroke:#ff0000,stroke-width:3px
    linkStyle 1 stroke:#ff0000,stroke-width:3px
    linkStyle 2 stroke:#ff0000,stroke-width:3px
```
