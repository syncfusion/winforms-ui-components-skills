---
name: syncfusion-winforms-markdown-viewer
description: Implement the Syncfusion WinForms Markdown Viewer (SfMarkdownViewer) to render Markdown in Windows Forms apps. Use for loading Markdown from strings, files, or URLs, handling hyperlink clicks, styling elements with MarkdownStyle, rendering Mermaid diagrams, and fixing WebView2 setup errors.
compatibility: Windows Forms (.NET or .NET Framework), Microsoft Edge WebView2 Runtime, Microsoft.Web.WebView2 1.0.4370.26, network access for remote Markdown and Mermaid diagrams
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
---

# Syncfusion WinForms Markdown Viewer

`SfMarkdownViewer` (namespace `Syncfusion.WinForms.MarkdownViewer`) displays Markdown as a formatted, scrollable document in a Windows Forms application. It renders headings, paragraphs, lists, links, images, tables, code blocks, block quotes, and Mermaid diagrams. It renders through the Microsoft Edge WebView2 Runtime, so the WebView2 package and runtime are prerequisites.

## Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- NuGet/assembly setup and WebView2 runtime requirement 
- Adding the control through the designer or in code
- First render with the `Source` property

### Loading Content
📄 **Read:** [references/loading-content.md](references/loading-content.md)
- Markdown string, local file path, file URI, HTTP/HTTPS URL
- Relative image resolution and missing-file behavior

### Events
📄 **Read:** [references/events.md](references/events.md)
- `HyperlinkClicked` event, `Url`, and `Cancel`
- Default navigation for http, https, mailto and other schemes

### Customization
📄 **Read:** [references/customization.md](references/customization.md)
- `Style` / `MarkdownStyle` properties for every Markdown element
- Fonts (pixel units), colors, background

### Mermaid Diagrams
📄 **Read:** [references/mermaid-diagrams.md](references/mermaid-diagrams.md)
- Mermaid code fences, `MermaidStyle`
- CDN (`cdn.jsdelivr.net`) network requirement

### Troubleshooting
📄 **Read:** [references/troubleshooting.md](references/troubleshooting.md)
- Designer `FileNotFoundException` for `Microsoft.Web.WebView2.WinForms`
- Content not rendering, links not opening, diagrams missing

## Decision Guide

| User wants to... | Go to |
|---|---|
| Add the control to a form | getting-started.md |
| Show a file, URL, or string | loading-content.md |
| Intercept or log link clicks | events.md |
| Change fonts, colors, backgrounds | customization.md |
| Show flowcharts or diagrams | mermaid-diagrams.md |
| Fix a designer or runtime error | troubleshooting.md |

## Quick Start

```csharp
using System.Windows.Forms;
using Syncfusion.WinForms.MarkdownViewer;

public partial class MainForm : Form
{
    public MainForm()
    {
        InitializeComponent();

        SfMarkdownViewer markdownViewer = new SfMarkdownViewer
        {
            Dock = DockStyle.Fill,
            Source = "# Hello\n\nRendered by **SfMarkdownViewer**."
        };

        Controls.Add(markdownViewer);
    }
}
```

Use `\n` escapes or a verbatim string (`@"..."`) for multi-line Markdown. A regular `"..."` literal cannot span lines in C#.

## Common Patterns

### Load a local file

```csharp
string filePath = Path.Combine(Application.StartupPath, "Content", "Readme.md");
markdownViewer.Source = filePath;
```

### Handle hyperlinks in the application

```csharp
markdownViewer.HyperlinkClicked += (sender, e) =>
{
    statusLabel.Text = e.Url;
    e.Cancel = true; // suppress default navigation
};
```

### Style headings and paragraphs

```csharp
markdownViewer.Style.H1Style.ForeColor = Color.MediumPurple;
markdownViewer.Style.H1Style.Font = new Font("Segoe UI", 50F, FontStyle.Regular, GraphicsUnit.Pixel);
markdownViewer.Style.ParagraphStyle.Font = new Font("Segoe UI", 15F, FontStyle.Regular, GraphicsUnit.Pixel);
```

## Key API

| Member | Purpose |
|---|---|
| `Source` | Markdown text, existing file path, file URI, or HTTP/HTTPS URL |
| `Style` (`MarkdownStyle`) | Appearance of rendered elements; style sizes use CSS pixels |
| `HyperlinkClicked` | Raised when a link is activated; args: `Url`, `Cancel` |

## Key Gotchas

- Install `Microsoft.Web.WebView2` (1.0.4370.26) if the designer throws a load exception.
- A value that looks like a file path but does not exist is not rendered as Markdown.
- Remote URLs and Mermaid diagrams need network access.
- Use `GraphicsUnit.Pixel` fonts in `MarkdownStyle`, since sizes are CSS pixels.
