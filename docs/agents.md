# AI agents and MCP

Connect Claude Code, Codex or any MCP client and compose with it in your open project.

Every action in the studio is a typed **operation**: add a track, write notes, voice-lead a progression, add an effect. The buttons call them, and so can an agent. Over the Model Context Protocol (MCP) each operation is a tool.

## The built-in agent

Open the **Agents** panel (<kbd>⌘</kbd> <kbd>2</kbd>), add your own key from Anthropic, OpenAI or a compatible provider, and ask for what you want to hear. Agents with your own keys are part of Pro; see [pricing](https://meloband.com/pricing).

## Claude Code, Codex and other clients

The MCP server that connects them is a package called `meloband-mcp`. It is not on npm yet; the [changelog](https://meloband.com/changelog) will say when it is. Once it is out you turn on the bridge in the **Agents** panel, add the server to your client and ask. The agent reads the song first and then works in it while you watch.

## What agents can do

Create and arrange tracks and clips, write and transform notes, write chord progressions, arpeggios and rhythms in key with the `theory_*` tools, add and set effects, automate parameters, mix and set markers. The full list is the operation registry; agents discover it automatically.

## Undo and trust

Agent edits appear live in your project. Each request is **one undo step**, so you can take back a whole idea at once.

## Headless

With no studio linked, the same server runs operations on an in-memory project and saves or loads `.studio.json` files. Useful for scripts and batch work.

---

← [Plugins and packs](plugins.md) · [All docs](README.md) · [Export](export.md) →
