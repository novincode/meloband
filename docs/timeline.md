# Timeline and arrangement

Tracks, clips, nested sequences, groups, sections and automation on the arrangement timeline.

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

## Speed and tempo

An audio clip can be stretched with the stretch tool (<kbd>E</kbd>), with or without its pitch. Right-click it to sync a loop to the tempo of the song, or to play it at half or double speed.

## Snapping

Snapping follows the grid, clip edges and markers. Toggle it with <kbd>S</kbd>.

## Nested clips and groups

Select clips and press <kbd>⌘</kbd> <kbd>Alt</kbd> <kbd>G</kbd> to fold them into one **nested clip**. Reuse it like any clip; double-click to edit inside, with a breadcrumb back (<kbd>Esc</kbd>). <kbd>⌘</kbd> <kbd>G</kbd> on tracks makes a **group**: a bus you can put effects on.

## Sections

Sections (verse, chorus, bridge) span every track. Duplicate, move, resize or delete a section and every clip inside follows.

## Automation

Press <kbd>A</kbd> to show automation lanes. Any parameter (volume, pan, sends, effect and instrument controls) can carry keyframes, drawn by hand or [recorded while you play](moves.md), with easing: linear, hold, ease in, ease out, smooth or exponential.

## Loop and markers

<kbd>L</kbd> toggles the loop region. Markers name places in the song and export with the MIDI file.

---

← [Your songs](home.md) · [All docs](README.md) · [Note editor (piano roll)](editor.md) →
