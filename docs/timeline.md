# Timeline and arrangement

Tracks, clips, timelines inside timelines, groups, sections and automation on the arrangement timeline.

The timeline is the song from left to right. Each row is a track; each block on it is a clip.

## Tracks

Add a track with <kbd>⌘</kbd> <kbd>T</kbd>: an instrument, drums, audio, a group bus or a return. Drag a track's header to reorder it, and use its buttons for mute, solo and record arm. Right-click a header for everything else.

## Playing

Press the ruler or an empty spot to put the playhead there; hold <kbd>Shift</kbd> for off the grid. <kbd>Space</kbd> plays from exactly that place, even in the middle of a long note, and pauses where you hear it. Move the playhead while it plays and the song goes on from there.

## Clips

| Action | How |
|---|---|
| Move | Drag the clip |
| Copy | <kbd>Alt</kbd>-drag, or <kbd>⌘</kbd> <kbd>D</kbd>. Copies stay [one pattern](patterns.md) |
| Move with the keys | <kbd>⇧</kbd> and the arrows; add <kbd>⌘</kbd> for a whole bar |
| Copy with the keys | <kbd>Alt</kbd> and the arrows |
| Jump the playhead | <kbd>⌘</kbd> <kbd>←</kbd> <kbd>→</kbd> to the next start or end |
| Pick another clip | The arrows alone. They never change the song |
| Trim | Drag either edge |
| Split at the playhead | <kbd>⌘</kbd> <kbd>E</kbd>, or the split tool (<kbd>C</kbd>) |
| Join | Select clips, <kbd>⌘</kbd> <kbd>J</kbd> |
| Mute | <kbd>0</kbd> |
| Open in the editor | Double-click, or <kbd>Enter</kbd> |

## Play a recording with an instrument

Hum, sing or beatbox, then press the microphone on the track and choose an instrument. A violin, a bass or a drum kit plays what you recorded, with your slides, vibrato and loudness. The recording stays underneath, and the **Voice** switch brings it back. **Performance** sets how closely the instrument follows you: tuning, slides, vibrato, dynamics, timing and octave. Notes you change by hand stay changed when you turn a setting or pick another instrument.

## Speed and tempo

A recording keeps its own speed when you change the tempo, unless it is set to follow. After a change, a note at the bottom of the window says what happened and has one button to do the other. To choose for one clip, right-click it and open **Speed**. New recordings can follow from the start: turn on **New recordings follow the tempo** in the metronome options.

An audio clip can be stretched with the stretch tool (<kbd>E</kbd>), with or without its pitch. Right-click it to sync a loop to the tempo of the song, or to play it at half or double speed.

## Snapping

Snapping follows the grid, clip edges and markers. Toggle it with <kbd>S</kbd>.

## Timelines inside the song

A song is a timeline, and it can hold others. Select clips and press <kbd>⌘</kbd> <kbd>Alt</kbd> <kbd>G</kbd> to turn them into a **timeline** of their own: one clip plays it, and double-click opens it. Or start an empty one from the menu beside **Song**, which lists them all and shows where you are.

- Copies of the clip play the same timeline, so a change shows in all of them. **Make unique** (<kbd>⌘</kbd> <kbd>Alt</kbd> <kbd>U</kbd>) gives one copy its own.
- Tempo, meter and scale follow the song until you set them inside. Then that timeline has its own.
- One that is not placed anywhere stays in the song file: a sketch, another version, the next song of an album.

<kbd>⌘</kbd> <kbd>G</kbd> on tracks makes a **group**: a bus you can put effects on.

## Sections

Sections (verse, chorus, bridge) span every track. Duplicate, move, resize or delete a section and every clip inside follows.

## Automation

Press <kbd>A</kbd> to show automation lanes. Any parameter (volume, pan, sends, effect and instrument controls) can carry keyframes, drawn by hand or [recorded while you play](moves.md), with easing: linear, hold, ease in, ease out, smooth or exponential.

## Loop and markers

<kbd>L</kbd> toggles the loop region. Markers name places in the song and export with the MIDI file.

---

← [Coming from another app](other-apps.md) · [All docs](README.md) · [Note editor (piano roll)](editor.md) →
