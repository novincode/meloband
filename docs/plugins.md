# Plugins and packs

Add effects, instruments, sounds, panels and tools from a zip or a folder, choose which panel opens, and write your own.

A **pack** can bring effects, instruments, sounds, panels and tools. Everything it adds behaves like the rest of MeloBand: it can be automated, saved with the song, exported and used by agents.

## Installing

Drop a zip or a folder on the window, or open **Instruments → Packs → Install a pack**. When a pack brings code, MeloBand shows who made it, what it adds and what it may do, and waits for your yes.

- **A folder stays linked:** change a file in it and the pack updates in the open studio.
- **Plain sounds work too.** A folder of files named by note (`Piano_C3.wav`) becomes an instrument, and one with kicks, snares and hats becomes a drum kit.
- Switch a pack off, or right-click it to remove it. Songs that use it keep their settings.

MeloBand packs are made for MeloBand. VST and Audio Unit plugins are not supported.

## Choosing a panel

A pack can bring another panel for something you already have, such as a compressor with a big needle. Right-click the device and open **Panel** to choose. Your choice stays until you change it.

## What a pack may do

Sound code runs in the audio thread and panels run in a sealed page. Neither can see your files or your account. Working on the open song and using the internet are separate permissions, and you see them before you install.

## Writing one

A pack is a folder with a `meloband.json`:

```json
{
  "id": "acme.soft-drive",
  "name": "Soft Drive",
  "version": "1.0.0",
  "effects": [{
    "id": "drive", "name": "Soft Drive", "dsp": "drive.js",
    "params": { "drive": { "label": "Drive", "min": 1, "max": 20, "default": 4 } }
  }]
}
```

`drive.js` gets the sound in small blocks and writes it back:

```js
effect(() => (input, output, params, frames) => {
  for (let c = 0; c < 2; c++)
    for (let i = 0; i < frames; i++)
      output[c][i] = Math.tanh(input[c][i] * params.drive);
});
```

That is a whole effect, with a knob you can automate. Add `"panel": "panel.html"` to draw your own:

```html
<mb-knob param="drive" size="64"></mb-knob>
<mb-scope show="spectrum"></mb-scope>
<script>
  meloband.on("sound", ({ after }) => { /* the level in dB, about 30 times a second */ });
</script>
```

A panel is an ordinary web page. Use plain HTML and CSS, or bundle React into one file. The controls `mb-knob`, `mb-fader`, `mb-switch`, `mb-choice`, `mb-scope` and `mb-keys` are ready to use.

**Instruments** use `instrument(({ sampleRate, velocity }) => (output, params, frames, note) => stillSounding)`. **Tools** use `tool(async (input) => …)` and `meloband.call("note.update", …)`, the same actions agents have; add `"permissions": ["document"]`. One run is one undo step.

An agent connected to MeloBand can write a pack, install it with your yes and use it at once.

---

← [Perform](perform.md) · [All docs](README.md) · [AI agents and MCP](agents.md) →
