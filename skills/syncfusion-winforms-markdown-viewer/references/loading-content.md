# Loading Markdown Content

## Table of Contents
- [Overview](#overview)
- [Load a Markdown string](#load-a-markdown-string)
- [Load a local file](#load-a-local-file)
- [Load content from a URL](#load-content-from-a-url)
- [Choosing a source](#choosing-a-source)
- [Gotchas](#gotchas)

## Overview

The `Source` property accepts four kinds of values:

- Raw Markdown text
- An existing local file path
- A file URI
- An HTTP or HTTPS URL

## Load a Markdown string

```csharp
markdownViewer.Source = @"# What is the Markdown Viewer?

The Windows Forms Markdown Viewer renders and previews Markdown files.

# Header 1
Used for the main title or top-level heading.

## Header 2
Used to define major sections.";
```

## Load a local file

Relative image paths in the document resolve from the folder that contains the Markdown file.

```csharp
using System.IO;
using System.Windows.Forms;

string filePath = Path.Combine(Application.StartupPath, "Content", "Readme.md");
markdownViewer.Source = filePath;
```

Ship the file with the app (for example, set **Copy to Output Directory**) so `Application.StartupPath` contains it at runtime.

## Load content from a URL

```csharp
markdownViewer.Source = "https://raw.githubusercontent.com/syncfusion/winforms-demos/master/README.md";
```

Remote content requires network access.

## Choosing a source

| Situation | Use |
|---|---|
| Content built at runtime or embedded in code | Markdown string |
| Documentation shipped with the app | Local file path |
| Content hosted online | HTTP/HTTPS URL |

## Gotchas

- If a value looks like a file path but the file does not exist, the control does not render it as Markdown. Check `File.Exists(path)` first when the path comes from user input or configuration.
- Use verbatim strings (`@"..."`) for multi-line Markdown.
- The control also loads Mermaid support from a CDN when the document contains a Mermaid diagram, so that case needs network access too.
