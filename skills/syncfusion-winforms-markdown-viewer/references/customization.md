# Customizing SfMarkdownViewer

## Table of Contents
- [Overview](#overview)
- [MarkdownStyle properties](#markdownstyle-properties)
- [Customize element styles](#customize-element-styles)
- [Gotchas](#gotchas)

## Overview

The `Style` property exposes a `MarkdownStyle` object that controls the appearance of rendered elements. Style sizes use CSS pixels. The viewer re-renders when a style value changes.

## MarkdownStyle properties

| Property | Applies to |
|---|---|
| `BackColor` | Background of the rendered document |
| `ParagraphStyle` | Paragraph text |
| `HeaderStyle` | Default style for headings |
| `H1Style` to `H6Style` | Individual heading levels |
| `ListStyle` | Ordered and unordered lists |
| `TableStyle` | Tables, including header and content cells |
| `BlockQuoteStyle` | Block quotes |
| `InlineQuoteStyle` | Inline code |
| `ThematicStyle` | Horizontal rules |
| `LinkStyle` | Hyperlinks |
| `CodeBlockStyle` | Fenced code blocks |
| `MermaidStyle` | Mermaid diagram background and border |

Each element style exposes properties suited to its content, such as font, foreground, background, or border settings.

## Customize element styles

Set properties on the viewer's existing `Style` object.

```csharp
using System.Drawing;
using Syncfusion.WinForms.MarkdownViewer;

markdownViewer.Source = @"# What is the Markdown Viewer?

The Markdown Viewer renders Markdown with full formatting support.

# Header 1

Used for the main title.

## Header 2

Used to define major sections.";

markdownViewer.Style.H1Style.ForeColor = Color.MediumPurple;
markdownViewer.Style.H1Style.Font = new Font("Segoe UI", 50F, FontStyle.Regular, GraphicsUnit.Pixel);
markdownViewer.Style.H2Style.ForeColor = Color.MediumPurple;
markdownViewer.Style.H2Style.Font = new Font("Segoe UI", 50F, FontStyle.Regular, GraphicsUnit.Pixel);
markdownViewer.Style.ParagraphStyle.Font = new Font("Segoe UI", 15F, FontStyle.Regular, GraphicsUnit.Pixel);
```

## Gotchas

- Create fonts with `GraphicsUnit.Pixel`, because style sizes are CSS pixels. Point-based fonts will not match the sizes you expect.
- Modify the existing `Style` object instead of replacing it.
- The control's `BackColor` stays synchronized with `MarkdownStyle.BackColor`, so set either one, not conflicting values for both.
- Mermaid appearance is set through `MermaidStyle` (see the Mermaid reference).
