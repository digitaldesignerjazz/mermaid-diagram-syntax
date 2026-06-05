# Styling and Classes in Mermaid

## classDef - Reusable Styles

Define named styles that can be applied to multiple nodes.

```mermaid
flowchart LR
    classDef primary fill:#1e3a5f,color:#fff,stroke:#0ea5e9,stroke-width:2px
    classDef success fill:#166534,color:#fff
    classDef warning fill:#854d0e,color:#fff

    A[Start] --> B{Process}
    B --> C[Success]
    B --> D[Warning]

    class A,B primary
    class C success
    class D warning
```

## Inline style

Apply styles directly to a node.

```mermaid
flowchart LR
    A[Normal] --> B[Styled]
    style B fill:#f59e0b,color:#000,stroke:#b45309,stroke-width:3px
```

## Subgraph Styling

```mermaid
flowchart TB
    subgraph Layer1["Layer One"]
        A --> B
    end
    classDef layerStyle fill:#1e2937,color:#e0f2fe,stroke:#38bdf8
    class Layer1 layerStyle
```

## Theme Directives (Modern Way)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#0ea5e9' }}}%%
flowchart LR
    A --> B
```