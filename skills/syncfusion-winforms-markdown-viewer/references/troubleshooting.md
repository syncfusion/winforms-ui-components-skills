# Troubleshooting SfMarkdownViewer

## Designer: WebView2 assembly load exception

**Symptom:** Dragging `SfMarkdownViewer` from the Toolbox into a Windows Forms .NET Framework project that uses the installed Syncfusion WinForms build shows:

`System.IO.FileNotFoundException: Could not load file or assembly 'Microsoft.Web.WebView2.WinForms, Version=1.0.4370.26, Culture=neutral, PublicKeyToken=2a8ab48044d2601e' or one of its dependencies.`

**Cause:** The project lacks the `Microsoft.Web.WebView2` package that the control requires.

**Fix:**
1. Right-click the project in Solution Explorer and select **Manage NuGet Packages**.
2. In **Browse**, search for `Microsoft.Web.WebView2`.
3. Install version **1.0.4370.26**.
4. Rebuild the project.
5. Reopen the designer and drag the control from the Toolbox again.

`Syncfusion.SfMarkdownViewer.WinForms` depends on `Microsoft.Web.WebView2` 1.0.4370.26. An earlier version can cause assembly loading errors or designer exceptions from the version mismatch.

## Common issues

| Symptom | Likely cause | Action |
|---|---|---|
| Nothing renders | WebView2 Runtime missing | Install the Microsoft Edge WebView2 Runtime |
| File content not shown, path text is shown or blank | File does not exist | Verify the path with `File.Exists`; use a full path or `Application.StartupPath` |
| Relative images missing | Wrong base folder | Keep images relative to the folder of the Markdown file |
| Remote Markdown not loading | No network access | Check connectivity and proxy settings |
| Mermaid diagram not drawn | `cdn.jsdelivr.net` unreachable | Allow access to this host |
| Link click does nothing | Scheme is not http, https, or mailto | Handle `HyperlinkClicked` and act on `e.Url` |
| Fonts look wrong size | Point units used | Use `GraphicsUnit.Pixel` |
| Compile error on multi-line string | Regular string literal | Use `@"..."` or `\n` |
