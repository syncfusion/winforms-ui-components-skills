# Getting Started with SfMarkdownViewer

## Table of Contents
- [Prerequisites](#prerequisites)
- [Add the control with the designer](#add-the-control-with-the-designer)
- [Add the control in code](#add-the-control-in-code)
- [Display Markdown](#display-markdown)
- [Gotchas](#gotchas)

## Prerequisites

- A Windows Forms project targeting a framework supported by your application.
- The Syncfusion `SfMarkdownViewer` assemblies, or the NuGet package `Syncfusion.SfMarkdownViewer.WinForms`.
- The Microsoft Edge WebView2 Runtime. The control renders content through WebView2.
- The `Microsoft.Web.WebView2` NuGet package. `Syncfusion.SfMarkdownViewer.WinForms` depends on version **1.0.4370.26**.

## Add the control with the designer

Drag `SfMarkdownViewer` from the Visual Studio **Toolbox** onto the form. The required assembly references are added automatically.

If Visual Studio reports that it cannot load `Microsoft.Web.WebView2.WinForms`, install the `Microsoft.Web.WebView2` package (1.0.4370.26) in the project, rebuild, and drag the control again. See the troubleshooting reference for details.

## Add the control in code

1. Add the assembly references or install the NuGet package.
2. Create the control and add it to the form.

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
            Dock = DockStyle.Fill
        };

        Controls.Add(markdownViewer);
    }
}
```

## Display Markdown

Set `Source` to Markdown text, a local file path, a file URI, or an HTTP/HTTPS URL.

```csharp
SfMarkdownViewer markdownViewer = new SfMarkdownViewer
{
    Dock = DockStyle.Fill,
    Source = @"# What is the Markdown Viewer?

The MarkdownViewer control renders and previews Markdown files. It converts Markdown syntax into a clean, readable format and supports headings, lists, code blocks, tables, and other common structures.

# Header 1
Used for the main title or top-level heading in a Markdown document.

## Header 2
Used to define major sections within your Markdown content."
};

Controls.Add(markdownViewer);
```

## Gotchas

- Use a verbatim string (`@"..."`) or `\n` escapes for multi-line Markdown. A regular string literal cannot contain raw line breaks.
- Set `Dock = DockStyle.Fill` (or explicit `Size`/`Location`), otherwise the control may not be visible.
- Without the WebView2 Runtime on the machine, nothing renders.
