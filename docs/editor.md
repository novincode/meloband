# Note editor (piano roll)

Draw, edit and transform notes; chord stamps, scale lock, quantize, humanize and velocity.

Double-click a MIDI clip to open it in the note editor. Its time axis is linked to the timeline by default so bars line up; unlink it to zoom on its own.

## Tools

| Tool | Key | Use |
|---|---|---|
| Draw | <kbd>B</kbd> | Click to add a note; it uses the last length you set |
| Split | <kbd>C</kbd> | Slice a note in two |
| Erase | <kbd>X</kbd> | Click or drag over notes to remove them |

Drag a note to move it, drag its edge to resize it, <kbd>Alt</kbd>-drag to copy. The arrows alone pick the next note. <kbd>⇧</kbd> with the arrows moves it by a grid step or a semitone, <kbd>⌘</kbd> <kbd>⇧</kbd> by a bar or an octave, <kbd>Alt</kbd> copies it that way, <kbd>⌘</kbd> with up and down makes it louder or quieter, and <kbd>Alt</kbd> <kbd>⇧</kbd> makes it shorter or longer.

## Transform

From the toolbar or the right-click menu: **quantize** (with strength and swing), **humanize**, **legato**, transpose, invert, reverse, and velocity ramps for crescendos.

## Notes that play sometimes

Right-click a note and choose **Plays**: every time, 75, 50 or 25% of the time, or only the first or last round of a looped clip. The result is the same each time you play or export the song.

## Theory

The editor knows the project key. Scale rows are highlighted, scale lock keeps new notes in key, chord names appear above your notes, and chord stamps place a voiced chord with one click. The **Chords & theory** panel (<kbd>⌘</kbd> <kbd>3</kbd>) suggests what comes next.

## Views

The same clip has three views: **Piano roll**, **Steps** (for drums, see [beats](beat.md)) and **Score** (see [score](score.md)). They edit the same notes.

---

← [Timeline and arrangement](timeline.md) · [All docs](README.md) · [Beat maker (step sequencer)](beat.md) →
