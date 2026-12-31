<div align="center">

<a href="https://meloband.com"><img src="images/cover.png" alt="MeloBand, the creative music studio, playing a metal arrangement"></a>

<br>

<a href="https://app.meloband.com"><img src="images/open.png" alt="Open the studio" width="236"></a> <a href="docs/README.md"><img src="images/docs.png" alt="Read the docs" width="150"></a>

<a href="https://github.com/novincode/meloband/releases/latest/download/MeloBand-mac-arm64.dmg"><img src="images/mac.png" alt="Download for Mac" width="170"></a> <a href="https://github.com/novincode/meloband/releases/latest/download/MeloBand-win-x64.exe"><img src="images/windows.png" alt="Download for Windows" width="186"></a> <a href="https://github.com/novincode/meloband/releases/latest/download/MeloBand-linux-x86_64.AppImage"><img src="images/linux.png" alt="Download for Linux" width="170"></a>

**[Website](https://meloband.com)** · **[Docs](docs/README.md)** · **[What is new in 0.8.0](CHANGELOG.md)** · **[All downloads](#download)** · **[Report a bug](https://github.com/novincode/meloband/issues)**

</div>

---

MeloBand is a creative music studio for writing, recording, mixing and performing whole songs. It has a timeline, a note editor, real notation, a mixer, **146 instruments** and **26 effects**. No account is needed, and your songs stay on your device.

## What you can do with it

### Write

A timeline for the song, a note editor for the detail and an engraved score of the same notes, always in step. Draw notes, play them in, or write them with a pen. The studio knows your key, suggests the next chord and keeps bent notes in tune in scales from maqam to raga.

<img src="images/score.webp" alt="A guitar part as engraved music under the timeline">

[Timeline](docs/timeline.md) · [Note editor](docs/editor.md) · [Score](docs/score.md) · [Beat maker](docs/beat.md) · [World scales](docs/world-scales.md)

### Repeat an idea without losing it

Copy a clip or a phrase and the copies are one **pattern**: change one and all of them follow. Make one unique with a key, and drag any pattern back in from its card.

[Patterns](docs/patterns.md) · [Recording your moves](docs/moves.md)

### Play instruments that behave like themselves

Pluck the strings of a tar, press the keys of a grand, hit the skin of a daf. Each instrument is drawn as the real thing and answers where you touch it, with its strings, body and player under your control.

<p align="center"><img src="images/instrument.webp" alt="A tar in its own window, with its strings, player and body settings" width="82%"></p>

[Instruments and library](docs/library.md) · [Keys, MIDI and recording](docs/keys.md) · [Play them free on the site](https://meloband.com/tools)

### Shape the sound by dragging what you see

<table><tr>
<td width="50%"><img src="images/eq.webp" alt="Parametric EQ over a live spectrum"></td>
<td width="50%"><img src="images/room.webp" alt="Room: a 3D space with a sound source and a listener"></td>
</tr><tr>
<td><b>Parametric EQ</b> over the live spectrum. Type a frequency or a note.</td>
<td><b>Room</b>, a reverb you build: move the walls, the source and the ear.</td>
</tr></table>

Compressor, limiter, guitar amp, pitch correction, harmonizer, vocoder and the rest work the same way, and a Spectral Editor takes a cough out of a take.

[Mixer and effects](docs/mixer.md) · [EQ, dynamics, Room and Spectral Editor](docs/sound-tools.md)

### Use every screen

Float any panel, or move it to another display. It keeps playing, moving and answering shortcuts there.

<img src="images/windows.webp" alt="The Scope in a window over the studio, with spectrum, loudness and stereo field">

[Panels, windows and screens](docs/windows.md) · [Shortcuts](docs/shortcuts.md)

### Start from a finished song

43 productions come with the studio, from orchestral trap to bossa nova and Persian house. Open one, see how it was built, and change anything.

<img src="images/library.webp" alt="The library of songs made in MeloBand">

### Bring your own sounds, and your own tools

Add the sample folders on your computer to the library and drag from them as they are. Drop a **pack** on the window to add effects, instruments, panels or tools, see what it may do before it runs, or write one yourself with a little HTML and JavaScript.

[Sounds on your computer](docs/library.md) · [Plugins and packs](docs/plugins.md) · [Your songs in folders](docs/home.md)

### Play it live, or hand it to an agent

**Perform** turns your song into a live set: leap between sections on the beat, cut channels, sweep filters, throw echoes. The **Agents** panel works in the song you have open with your own provider key, and each request is one undo step.

[Perform](docs/perform.md) · [AI agents](docs/agents.md)

## Download

| System | File | For |
| --- | --- | --- |
| **Mac** | [MeloBand-mac-arm64.dmg](https://github.com/novincode/meloband/releases/latest/download/MeloBand-mac-arm64.dmg) | macOS 13 or later, Apple chip |
| | [MeloBand-mac-x64.dmg](https://github.com/novincode/meloband/releases/latest/download/MeloBand-mac-x64.dmg) | macOS 13 or later, Intel |
| **Windows** | [MeloBand-win-x64.exe](https://github.com/novincode/meloband/releases/latest/download/MeloBand-win-x64.exe) | Windows 10 or later, 64-bit |
| **Linux** | [MeloBand-linux-x86_64.AppImage](https://github.com/novincode/meloband/releases/latest/download/MeloBand-linux-x86_64.AppImage) | Any 64-bit system |
| | [MeloBand-linux-amd64.deb](https://github.com/novincode/meloband/releases/latest/download/MeloBand-linux-amd64.deb) | Debian, Ubuntu |

These links always give the newest version. Older ones are under [Releases](https://github.com/novincode/meloband/releases).

> [!NOTE]
> The downloads are not signed yet, so your system asks once.
> **Mac:** open MeloBand, then choose **Open Anyway** in System Settings → Privacy & Security. **Windows:** **More info** → **Run anyway**.

What the app adds to the studio at [app.meloband.com](https://app.meloband.com): song files you double-click, saving in place, the buffer size of your sound card, windows that stay on top, and no need for a connection. [More about the desktop app](docs/desktop.md)

## Docs

**Start**

- [Getting started](docs/getting-started.md) · Open the studio, make a beat, play a melody over it and export the song, in about five minutes.
- [Desktop app](docs/desktop.md) · MeloBand for Mac, Windows and Linux: song files, a native menu, buffer size and windows on every screen.
- [Panels, windows and screens](docs/windows.md) · Fill the screen with one panel, float it, or move it to a second display.
- [Your songs](docs/home.md) · Keep songs in folders, select many at once, cut, copy and paste them, and get back what you threw away.
- [Coming from another app](docs/other-apps.md) · Open Ableton Live, Cubase, Studio One and Bitwig projects in MeloBand, bring a song over from FL Studio or Logic, and make a video for it.

**Make music**

- [Timeline and arrangement](docs/timeline.md) · Tracks, clips, timelines inside timelines, groups, sections and automation on the arrangement timeline.
- [Note editor (piano roll)](docs/editor.md) · Draw, edit and transform notes; chord stamps, scale lock, quantize, humanize and velocity.
- [Beat maker (step sequencer)](docs/beat.md) · Program drums on a step grid with kit pad names, swing and the rhythm bank.
- [Score and notation](docs/score.md) · See and write your notes as engraved music, with pen and keyboard input, and export MusicXML and PDF.
- [Keys, MIDI and recording](docs/keys.md) · Play instruments with your computer keyboard, touch or a MIDI controller, and record MIDI and audio.
- [Patterns](docs/patterns.md) · Copies that follow each other. Change one and all of them change, or make one unique.
- [Recording your moves](docs/moves.md) · Turn knobs and faders while the song plays and keep what your hands did.
- [Sound shape](docs/sound-shape.md) · How long you hear a note. Hold it longer, let it ring, add echoes, vibrato or a pedal, on any instrument.

**Shape the sound**

- [Mixer and effects](docs/mixer.md) · Channel strips, dB faders, sends and returns, groups, device chains and the effects list.
- [Instruments and library](docs/library.md) · Keep your sounds, notes and presets in folders, drop in sample packs, and browse every instrument and effect.
- [World scales and microtones](docs/world-scales.md) · Maqam, dastgah, makam, raga, gamelan and more, with real microtones, on native instruments.
- [EQ, dynamics, Room and Spectral Editor](docs/sound-tools.md) · The large live pictures: shape a sound by dragging what you see.
- [Perform](docs/perform.md) · Play your own song live. Leap between sections on the beat, cut channels, sweep a filter, kill bands, roll and throw echoes, without changing the song.
- [Plugins and packs](docs/plugins.md) · Add effects, instruments, sounds, panels and tools from a zip or a folder, choose which panel opens, and write your own.

**Agents**

- [AI agents and MCP](docs/agents.md) · Connect ChatGPT, Claude, Cursor or any other AI to your open song with one link, and make music together.

**Reference**

- [Export](docs/export.md) · Export the mix as WAV, FLAC, MP3 or M4A, stems per track, a video, MIDI, MusicXML, PDF or the song file.
- [Keyboard shortcuts](docs/shortcuts.md) · Every default shortcut in the studio, and what the arrows do in each panel. All of them can be changed.

## Free and Pro

The free studio is a whole studio: make, record, mix and export a song, with no watermark. Pro adds every instrument and effect, unlimited tracks, stems, sheet music export and commercial use. [See pricing](https://meloband.com/pricing)

## Feedback

Found a bug or missing something you need? [Open an issue](https://github.com/novincode/meloband/issues/new/choose) or write to [hello@meloband.com](mailto:hello@meloband.com).

---

<sub>This repository holds the downloads, the docs and the issues of MeloBand. The source code is not public. © 2026 MeloBand · [Terms](https://meloband.com/terms) · [Privacy](https://meloband.com/privacy)</sub>
