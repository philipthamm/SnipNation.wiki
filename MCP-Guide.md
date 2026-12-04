SnipNation provides a local Model Context Protocol server for MCP clients. It can capture Windows screenshots, list and edit saved screenshots, and export the rendered images. Use it when you want a client to assemble a first draft of a guide that you will review.

## Connect a local client

1. [Install SnipNation](https://github.com/philipthamm/SnipNation/wiki/Installation) on Windows 11.
2. In your MCP client's local server settings, choose a **stdio** server. Use the full path to your installed **SnipNation.exe** as the command and pass **--mcp** as the single argument.
3. Run the client in the Windows desktop session you want to capture. The client starts the server on demand.
4. Check that the client can see the SnipNation tools. Use the client configuration format it supports.

For a client that accepts `mcpServers` JSON, replace the example executable path with the installed location on your PC.

```json
{
  "mcpServers": {
    "snipnation": {
      "command": "C:\\Users\\Alex\\AppData\\Local\\SnipNation\\current\\SnipNation.exe",
      "args": ["--mcp"]
    }
  }
}
```

The client can receive screenshot data when a capture or preview is requested. Prepare a shareable sample desktop and check the preview before exporting.

## Ask the client to draft a guide

Use the **create_guide** prompt if your client exposes MCP prompts. For example, give it this task with a local output folder:

> Capture the sample document that I have open. Add a numbered callout for the heading and one for the first paragraph. Export an annotated PNG and write two short instructions that match the markers. Show me the preview before exporting.

1. Bring the intended window into view. The client can call `list_capture_targets` and inspect the window or display IDs.
2. Use `capture_screenshot` to capture a visible window, a display, or a region. Ask for the **interactive** target if you want to pick the area yourself using the normal overlay.
3. Review the screenshot before the client calls `edit_screenshot`. Ask it to add numbered callouts and, where useful, a crop or an arrow. If needed, use `open_editor` to make manual adjustments.
4. Use `export_screenshot` to write the PNG to a full Windows path. Review the exported file and check that each instruction points to the right part of the image.

![Editor showing the heading and numbered callouts for a guide](https://raw.githubusercontent.com/philipthamm/SnipNation/readme-screenshots/editor-light.png)

For accepted coordinates, revision handling, and the full tool reference, see the [MCP configuration and tool reference](https://github.com/philipthamm/SnipNation/blob/main/MCP.md).
