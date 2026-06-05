# Mermaid Diagram Syntax Guide

**Advanced techniques for beautiful, interactive, and maintainable Mermaid diagrams**

This repository is a practical, copy-paste-ready reference for advanced Mermaid syntax, focusing on real-world usage in documentation, architecture diagrams, presentations, and interactive web content.

## Repository Structure

- `README.md` - This overview
- `styling-and-classes.md` - classDef, style, and theming
- `click-events.md` - Making diagrams interactive
- `subgraphs-complex-labels.md` - Complex subgraphs and edge/node labels
- `advanced-techniques.md` - Directives, themes, mindmaps, and more
- `nexus-architecture-example.md` - Full real-world example (NEXUS layered architecture)

## Quick Start

```mermaid
flowchart TB
    A[Start] --> B{Decision}
    B -->|Yes| C[Action]
    B -->|No| D[Alternative]
```

## Why This Guide Exists

Mermaid is powerful, but many advanced features have subtle syntax rules that cause parse errors (especially with edge labels, complex subgraphs, and styling). This repo documents battle-tested patterns that work reliably across Mermaid Live, GitHub, Obsidian, VS Code, and documentation sites.

---

**Created as part of the NEXUS project exploration**