# AI agents and MCP

Connect ChatGPT, Claude, Cursor or any other AI to your open song with one link, and make music together.

Every action in the studio is a typed **operation**: add a track, write notes, voice-lead a progression, add an effect. The buttons call them, and so can an agent. Over the Model Context Protocol (MCP) each operation is a tool.

## The built-in agent

Open the **Agents** panel (<kbd>⌘</kbd> <kbd>2</kbd>), add your own key from Anthropic, OpenAI or a compatible provider, and ask for what you want to hear. Agents with your own keys are part of Pro; see [pricing](https://meloband.com/pricing).

## Connect the AI you already use

Open the **Agents** panel, choose **Connect** and pick your AI. The studio switches its link on and gives you one address. Give that address to your AI once; it stays the same from then on.

| Your AI | What to do |
|---|---|
| ChatGPT | [Plugins](https://chatgpt.com/plugins), **+**, **Add custom MCP server**, paste the link, choose **No authentication**. In a chat, call it with **@** |
| Claude | [Connectors](https://claude.ai/customize/connectors), **Add custom connector**, paste the link, **Add** |
| Claude Code, Codex, Gemini CLI | Copy the command from the panel and run it in a terminal |
| Cursor, VS Code | One button in the panel adds it |
| Anything else that speaks MCP | It is a remote server over streamable HTTP, with no sign-in. **Copy a message for the AI** gives you words to paste, and an agent that can edit its own settings does the rest |

Then ask: *"What is in my song?"* The AI reads the song first and works in it while you watch. Keep the studio open: the work happens there, with your sounds. ChatGPT asks before it changes something, and a company account may need its owner to allow connectors.

The address works like a key: whoever has it can work in your open studio. **Make a new link** in the menu beside the switch ends the old one, and the switch turns it off altogether.

## Only on this computer

If nothing should leave your machine, choose **This computer** in the same panel. The MCP server then runs beside your AI and speaks to the studio over a local port. It needs Node 20 or newer:

```bash
claude mcp add meloband -- npx -y https://meloband.com/mcp.tgz
```

For the Claude desktop app there is one file to open and install: [meloband.mcpb](https://meloband.com/meloband.mcpb).

## What agents can do

Create and arrange tracks and clips, write and transform notes, write chord progressions, arpeggios and rhythms in key with the `theory_*` tools, add and set effects, automate parameters, mix and set markers. The full list is the operation registry; agents discover it automatically.

## Undo and trust

Agent edits appear live in your project. Each request is **one undo step**, so you can take back a whole idea at once.

## Headless

With no studio open, the server on your computer runs operations on an in-memory project and saves or loads `.studio.json` files. Useful for scripts and batch work.

## Videos

An agent can make the song's [video](export.md) too. `film_kit` tells it every kind of picture and effect with its settings, `film_arrange` and `film_layer` build the scene, `film_look` shows it what the video looks like at the beats it asks for, and `film_export` saves the file. Looking and saving need the studio open.

---

← [Plugins and packs](plugins.md) · [All docs](README.md) · [Export](export.md) →
