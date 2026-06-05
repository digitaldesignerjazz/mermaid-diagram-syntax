# Real-World Example: NEXUS Layered Architecture

This is a production-grade example using all the best practices from this repository.

```mermaid
flowchart TB
    subgraph L1["Unity Immersive Layer"]
        direction TB
        U1[Player Actions]
        U2[World State]
        U3[Emotional Context]
    end

    subgraph L2["AI Agent Swarm + Emotional Core"]
        direction TB
        A1[Perception]
        A2[Decision Making]
        A3[Emotional State]
        A4[Creative Influence]
    end

    subgraph L3["Mesh + Blockchain Coordination"]
        direction LR
        M["Mesh Networking Fabric<br/>(Yggdrasil / NovaNet / QNET)"]
        B["Blockchain Anchor Layer<br/>(XCoin / QCoin)"]
        M <-->|Event Anchoring + Broadcast| B
    end

    subgraph L4["Suno Generative Music Engine"]
        direction TB
        S1[Parameter Ingestion]
        S2[Stem Modulation]
        S3[Real-time Reactivity]
    end

    L1 <-->|Bidirectional<br/>Actions ↔ Behaviors| L2
    L2 <-->|Telemetry + Commands| M
    L2 -->|Significant Events| B
    
    %% Safest pattern: intermediate node for complex label
    L1 & L2 & M & B --> State["NEXUS State Vector<br/>Health • Mood • Events • Actions"]
    State --> L4
    
    L4 -->|Adaptive Audio| L1

    classDef layer fill:#1e3a5f,color:#fff,stroke:#38bdf8,stroke-width:2px
    class L1,L2,L3,L4 layer
```

**Key Techniques Used:**
- Intermediate node for the parameter vector label (avoids parse errors)
- `<br/>` only inside node labels
- `classDef` + `class` for consistent styling
- Clear direction in subgraphs
- Short, descriptive edge labels where possible

This pattern scales well for architecture documentation and presentations.