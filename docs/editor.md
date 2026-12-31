# Note editor (piano roll)

Draw, edit and transform notes; chord stamps, scale lock, quantize, humanize and velocity.

Double-click a MIDI clip to open it in the note editor. Its time axis is linked to the timeline by default so bars line up; unlink it to zoom on its own.

## Tools

| Tool | Key | Use |
|---|---|---|
| Draw | <kbd>B</kbd> | Click to add a note; it uses the last length you set |
| Slice | <kbd>C</kbd> | Click a note to cut it in two, or draw a line through several |
| Erase | <kbd>X</kbd> | Click or drag over notes to remove them |

Drag a note to move it, drag its edge to resize it, <kbd>Alt</kbd>-drag to copy. The arrows alone pick the next note. <kbd>⇧</kbd> with the arrows moves it by a grid step or a semitone, <kbd>⌘</kbd> <kbd>⇧</kbd> by a bar or an octave, <kbd>Alt</kbd> copies it that way, <kbd>⌘</kbd> with up and down makes it louder or quieter, and <kbd>Alt</kbd> <kbd>⇧</kbd> makes it shorter or longer.

## Writing outside the clip

The part of the grid outside the clip is darker. Draw or drag a note there, before the start or after the end, and the clip grows by whole bars to hold it, up to the next clip on the track. The colored bar on the ruler shows how long the clip is; drag its ends to change that.

## Ghost notes

The ghost button in the toolbar shows what plays around your notes, faint and in each track's color. Pick **Clips before and after** for the rest of the same track, any other tracks, or all of them. Ghost notes are only there to look at.

## Transform

From the toolbar or the right-click menu: **quantize** (with strength and swing), **humanize**, **legato**, transpose, invert, reverse, and velocity ramps for crescendos.

## Note tools

Pick some notes, or none for the whole clip, and open a tool. Turn the settings while the song plays: the notes change as you go, and it is all one undo step. **Put back** returns the notes as they were. **Keep** lets the next tool work on top of this one.

| Tool | Keys | Use |
|---|---|---|
| Chop | <kbd>Alt</kbd> <kbd>U</kbd> | Cut notes into a rhythm you draw or pick, with rests, accents and held steps |
| Chop at the grid | <kbd>⌘</kbd> <kbd>U</kbd> | Cut every note into grid steps at once |
| Arpeggio | <kbd>Alt</kbd> <kbd>A</kbd> | Play chords one note at a time, over up to four octaves |
| Strum | <kbd>Alt</kbd> <kbd>S</kbd> | Spread a chord like a hand across strings |
| Roll | <kbd>Alt</kbd> <kbd>F</kbd> | Flams, drags and drum rolls |
| Length | <kbd>Alt</kbd> <kbd>L</kbd> | From staccato to legato |
| Loudness | <kbd>Alt</kbd> <kbd>X</kbd> | Contrast, waves and variation |
| Chance | <kbd>Alt</kbd> <kbd>R</kbd> | New ideas from the same notes, in key |
| Range | <kbd>Alt</kbd> <kbd>K</kbd> | Fold notes between two keys, or turn them upside down or backwards |

<kbd>⇧</kbd> <kbd>I</kbd> selects every note that is not selected.

## Connections

Connect notes with <kbd>J</kbd> and one flows into the next. Violins, flutes and voices change notes the way people do: the finger slides part of the way and jumps the rest, lands a little past the note, and the bow gives way for a moment. Synths keep their clean glide.

- Drag the two ends of a line to say when it leaves and when it lands.
- Double-click a line, or press <kbd>⌥</kbd> <kbd>J</kbd>, to open its window. Pick a way of playing it, or pull the picture itself: the finger, the overshoot, the loudness. Double-click the curve to add a point.
- <kbd>⇧</kbd> click a line to take it away. <kbd>⇧</kbd> drag still draws a box over notes.
- Pick several notes and the window shapes them together. Where they differ it says Mixed; turn it and they all follow.
- Whole track sets how every connection of the track is played, unless it has a way of its own.

**Transient**, on the instrument, sets how hard notes begin: at 0% they melt into each other, at 100% every note speaks again. **Humanize** makes strings, winds and voices a little uneven, the way people are. Set the amount, and how much of it goes to timing, slides, pitch, loudness, vibrato, beginnings and tone, or switch it off.

## Ornaments

The fast movements players add with a finger or the throat. Select notes, right-click, **Ornament**, or press one in the note panel.

- **Touch** brushes a neighbor and lets go (grace note, eshareh). **Lean** rests on the neighbor first (appoggiatura, tekye).
- **Mordent**, **Turn**, **Cut and tap** and **Trill** move around the note.
- **Flip** jumps up and back a few times, the way a voice breaks (tahrir, yodel).
- **Flutter** trembles in loudness. On plucked and struck strings it becomes many quick strokes (riz, tremolo).

Each instrument does them in its own way: a bow goes on sounding, a setar or a tar pulls the finger off the string, a piano strikes real notes.

## Notes that play sometimes

Right-click a note and choose **Plays**: every time, 75, 50 or 25% of the time, or only the first or last round of a looped clip. The result is the same each time you play or export the song.

## Theory

The editor knows the project key. Scale rows are highlighted, scale lock keeps new notes in key, chord names appear above your notes, and chord stamps place a voiced chord with one click. The **Chords & theory** panel (<kbd>⌘</kbd> <kbd>3</kbd>) suggests what comes next.

## Views

The same clip has three views: **Piano roll**, **Steps** (for drums, see [beats](beat.md)) and **Score** (see [score](score.md)). They edit the same notes.

---

← [Timeline and arrangement](timeline.md) · [All docs](README.md) · [Beat maker (step sequencer)](beat.md) →
