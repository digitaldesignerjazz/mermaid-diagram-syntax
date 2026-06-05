# Subgraphs and Complex Labels

## Safe Subgraph with Complex Label

```mermaid
flowchart TB
    subgraph L1["Unity Immersive Layer<br/>Real-time bidirectional"]
        U1[Player Actions]
        U2[World State]
    end

    classDef layer fill:#1e3a5f,color:#fff,stroke:#38bdf8
    class L1 layer
```

## Why Edge Labels Often Break

Putting long text + `<br/>` + parentheses directly in an edge label (`-->|long text<br/>(details)|`) frequently causes parse errors in many renderers.

**Solution:** Use an intermediate node as the label (most reliable pattern).

```mermaid
flowchart TB
    A & B --> State["NEXUS State Vector<br/>Health • Mood • Events • Actions"]
    State --> C
```

## Recommended Patterns

1. Short edge labels
2. Intermediate label nodes for complex descriptions
3. `<br/>` is safe inside node labels (`["text<br/>more"]`)
4. Test in https://mermaid.live first