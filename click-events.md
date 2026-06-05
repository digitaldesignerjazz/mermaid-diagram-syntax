# Click Events in Mermaid

Make nodes clickable (works in Mermaid Live, many docs sites, and when rendered to SVG/HTML).

## Basic Click

```mermaid
flowchart LR
    A[Click me] --> B[Target]
    click A "https://example.com" "Tooltip text"
```

## Click with JavaScript (Advanced)

```mermaid
flowchart LR
    A[Run Action] --> B
    click A call myFunction() "Custom action"
```

**Note:** JavaScript click handlers only work when the diagram is rendered in an environment that supports it (e.g. custom web page with Mermaid + your JS).

## Best Practice

Use click events sparingly and always provide a tooltip. They work great for architecture diagrams that link to deeper documentation or live dashboards.