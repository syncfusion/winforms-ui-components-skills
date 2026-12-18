# Mermaid Diagrams in SfMarkdownViewer

## Overview

The viewer renders Mermaid code blocks as diagrams. Assign Markdown containing a `mermaid` code fence to `Source`.

## Render a flowchart

````csharp
markdownViewer.Source = @"# Mermaid Flowchart

Mermaid flowcharts describe processes and decision trees in plain text.

---

```mermaid
flowchart TD
    A[User Opens App] --> B[MarkdownViewer Loads]
    B --> C{Contains Mermaid?}
    C -->|Yes| D[Render Diagram]
    C -->|No| E[Render Plain Markdown]
    D --> F[Display Enhanced Output]
    E --> F
```
";
````

## Customize appearance

Use `markdownViewer.Style.MermaidStyle` to change the diagram's background and border.

## Network requirement

The control loads Mermaid from `cdn.jsdelivr.net`, and only when the Markdown contains a Mermaid diagram. Make sure the application can reach this host, or diagrams will not render.

## Gotchas

- In a verbatim string, the triple backticks are fine, but any double quote inside the diagram must be doubled (`""`).
- Offline or firewalled environments will show no diagram. Allow `cdn.jsdelivr.net` or avoid Mermaid there.
