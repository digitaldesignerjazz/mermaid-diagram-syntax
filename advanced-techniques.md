# Advanced Mermaid Techniques

## Init Directives (Theme + Config)

```mermaid
%%{init: { 'theme': 'neutral', 'flowchart': { 'curve': 'basis' } } }}%%
flowchart LR
    A --> B
```

## Mindmap

```mermaid
mindmap
  root((Mermaid))
    Styling
    Click Events
    Subgraphs
```

## Git Graph

```mermaid
gitGraph
    commit id: "init"
    branch develop
    commit id: "feature"
    checkout main
    merge develop
```

## Best Practices Summary

- Keep edge labels short
- Use intermediate nodes for rich descriptions
- Prefer `classDef` + `class` over many inline `style`
- Always test complex diagrams in Mermaid Live Editor
- For documentation sites, the intermediate node pattern is the most reliable