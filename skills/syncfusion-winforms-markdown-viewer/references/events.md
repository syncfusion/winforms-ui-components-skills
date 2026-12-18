# Events in SfMarkdownViewer

## Table of Contents
- [HyperlinkClicked event](#hyperlinkclicked-event)
- [Cancel default navigation](#cancel-default-navigation)
- [Get the clicked URL](#get-the-clicked-url)
- [Gotchas](#gotchas)

## HyperlinkClicked event

`HyperlinkClicked` is raised when a hyperlink in the rendered document is activated. Its arguments are `MarkdownHyperlinkClickedEventArgs`:

| Member | Description |
|---|---|
| `Url` | The clicked URL |
| `Cancel` | Set to `true` to cancel the default navigation |

Default behavior: HTTP, HTTPS, and mailto links open in the system handler. Other URL schemes raise the event but do not trigger default navigation.

## Cancel default navigation

Cancel the default action when the application should handle the link itself.

```csharp
markdownViewer.HyperlinkClicked += MarkdownViewer_HyperlinkClicked;

private void MarkdownViewer_HyperlinkClicked(object sender, MarkdownHyperlinkClickedEventArgs e)
{
    e.Cancel = true;
}
```

## Get the clicked URL

```csharp
private void MarkdownViewer_HyperlinkClicked(object sender, MarkdownHyperlinkClickedEventArgs e)
{
    string url = e.Url;
    statusLabel.Text = url;
}
```

## Gotchas

- Subscribe to the event once. Subscribing repeatedly (for example, each time a form is shown) runs the handler multiple times.
- Because custom schemes never navigate by default, the event is the only way to act on them (for example, an in-app link such as `app://settings`). Handle them in the handler.
- If you open links yourself, validate `e.Url` (allow-list the schemes and hosts) before launching it, since the content may come from an untrusted source.
