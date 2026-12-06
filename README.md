# Aircad

Get professional drawings without knowing CAD. [Aircad](https://aircad.com)
brings precise 2D drafting and 3D modeling right into your conversation—no CAD
experience or open browser tab required. The plugin connects the Aircad MCP
server and adds skills for modeling, drawing sets, and reusable commands.

Describe what you need, drop in a sketch or reference photo, or upload an
existing file. Your assistant works directly on your Aircad drawings in chat:
viewing drawings inline, modeling in 3D, laying out dimensioned drawing sets
with plans, elevations, sections, and title blocks, and importing or exporting
DWG, DXF, STEP, Rhino 3DM, glTF and GLB, STL, OBJ, SVG, and PDF.

It works in Claude (web, desktop, mobile, Cowork, and Claude Code), ChatGPT
and Codex, Antigravity, and Gemini CLI.

## Install

In the Claude and ChatGPT apps, add Aircad from the plugin directory. From a
terminal:

```
# Claude Code
/plugin install aircad --marketplace aircadinc/aircad-plugin

# Gemini CLI
gemini extensions install https://github.com/aircadinc/aircad-plugin

# Antigravity CLI
agy plugin install https://github.com/aircadinc/aircad-plugin
```

Any other MCP client can connect to the server directly at
`https://mcp.aircad.com/mcp`.

## Use it

1. Install the plugin and connect Aircad. You sign in with your Aircad
   account; no server address or key to paste.
2. Ask for what you need right in chat: "Show me my bracket drawing", "Model a
   steel base plate with four bolt holes", "Make a layout with plan and front
   views at 1:20 and export it to PDF", or "Import this STEP file into Aircad".
3. Open any file in Aircad in your browser or desktop app whenever you want to
   edit interactively, review assistant changes as tinted drafts on the canvas,
   or save reusable commands.

When you work directly in chat, edits save to your file and show up in the
inline viewer (and are full versions in your file's history). When you also
have a file open in Aircad, the first time an assistant touches it Aircad asks
you to allow it, and changes arrive as tinted drafts until you apply them
(unless you turn on Auto-apply file edits for that assistant). The assistant
can list, create, fork, import, and export your files, but it can't delete,
rename, move, or share them.

## Skills

- **model-in-aircad**: build a 3D model from a description, sketch, or
  reference image, with repeated parts as blocks and a check from two views.
- **drawing-set**: layouts, viewports at a drawing scale, sections,
  dimensions, notes, and a title block.
- **write-a-command**: save a command with inputs and a preview, then try it
  on the command line.

## Data

The assistant reaches your Aircad files through `mcp.aircad.com` only after
you sign in and approve it. What it reads and writes is sent to the assistant
you use, under that assistant's terms. The plugin itself is Markdown and JSON:
it stores nothing and sends nothing on its own. See the
[privacy policy](https://aircad.com/privacy) and the
[assistants guide](https://aircad.com/docs/assistants), which also covers
disconnecting an assistant.

## Support

[aircad.com/docs/assistants](https://aircad.com/docs/assistants), or report
a problem from the app menu in Aircad (Shift+Cmd+B, or Shift+Ctrl+B).

## License

MIT
