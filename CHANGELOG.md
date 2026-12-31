# Playtest 3 · Everything new and improved

**December 30, 2026** · [Download the Playtest edition](https://github.com/coolaedev-boop/tapeout-playtest/releases/tag/PT3-20261230.2)

## A new route through the campaign

The opening zoom from the desk down to a transistor is back. Bobbin’s long voiced tour is gone. If you need help, the last hint can show an outline of the next chip or strip right on the board.

| Chapter | Levels in PT3 | Try this |
| --- | ---: | --- |
| Switches | 13 | Light a lamp, discover NAND and build a combination lock. |
| Numbers | 17 | Make a half adder, connect a ribbon, build an ALU and finish a calculator. |
| Memory | 16 | Store a bit, build RAM, play a note and finish the beat machine. |
| Pictures | First 3 | Go from *One Dot* to *Sweep* and *Paint by Gates*. |

You can take three chapter exams. **Test out** now gives you the pins and earned chips, remembers the exam board separately and checks for outputs tied to a fixed answer. A naming prompt can no longer block the first lesson. Lessons have Learn pages, and grading explains unreadable outputs.

## Build, move and paint

- **Updated in 20261230.2** — Signal and Ribbon now follow your drag directly, including diagonals. Press **A** to toggle square bends and **T** while dragging to flip a bend. Right-click or press **Esc** to back up a corner. **F** fits the board.
- **Draw 2–16 lanes** with adjustable spacing, wire rows of pins and select a whole signal. Move or copy a block with a preview, turn or mirror it, then stamp more copies.
- **Move a chip** and attached tape follows it around other parts. Ribbons swing and settle. Reduced motion makes them settle immediately. One undo restores the move.
- **Paint tape, ribbons or a whole signal.** Press **B** for the brush, **C** for the color wheel, **I** to sample and **X** for the previous color. Hold **Shift** or the left bumper to follow a signal. Undo takes back a whole stroke.
- Choose thin, normal, thick or extra-thick tape and ribbons. Use sharp corners if you prefer them. Keyboard shortcuts can be remapped. Press **J** to reach controls by keyboard.

## Follow a signal into a game

- **Layouts** group tools around the job. Press **F8** to choose a layout. A lesson can open its own layout and restore yours when you leave.
- **Memory** shows named values and where data lives. Hold a word at its current value, compare two moments or find what changed.
- **Sound** brings beats, tunes and sound effects together. Try *Your First Note* and *Beat Machine*.
- **Play** puts a compatible board’s screen and controls in the window. Change the button bindings and try the included *Catch the Star*, *Hop* and *Title Screen* boards. With a compatible board, **Take it out** creates a portable cartridge.
- **Longer rewind** stores changes to memory so more history fits. Scrub the tape deck, revisit inputs and edits, or loop a moment. The time available depends on the board and the rewind memory budget.
- **Tapeout** previews timing, power and design estimates. These are models of a design, not measurements from a fabricated chip.

## Fixes you can feel

- Gate clicks now land on the intended side. Parts land where their previews appear, tape snaps to the middle of lights and Shift-drag handling has been corrected.
- New ribbons match the starting pin width. The preview identifies the wires you are about to connect. Reversing direction also reverses the ribbon.
- Stamps respect both spacing settings. Their controls fit smaller windows, and previews are easier to see on a light board.
- Bobbin no longer takes a click meant for tape in your hand. Dismissing a note with the controller no longer opens a menu on the same press.
- Returning to the window clears stale stick and trigger state. This targets the reported Linux cursor drift. We still need feedback from CachyOS users.
- Corrected missing and misplaced sound cues, buffered music ahead of playback and stopped panels interrupting the music. Late effects are dropped instead of playing out of time.
- Boards with speakers spend less time checking audio. The fast simulator accepts more circuits with write-only screens or pulled reset pins.
- Older save checks cover two opens of 79 boards and their scores from each earlier test. **PT3 uses its own Playtest profile**, so keep your PT2 saves. Old progress cannot unlock content outside this edition.
- Import checks limit file size, expansion and nesting. Package checks reject debug symbols, personal paths and unexpected resources.
- Windows and Linux now launch as **Tapeout.exe** and **Tapeout**. The renderer can fall back to OpenGL when Vulkan initialization fails.

## What the earlier previews showed

The wider game also has work on sprite animation, maps and scenes, assembly, Small C, custom languages, tracing a pixel back to its writer, later console and computer chapters, and PCB tools. The manual and concept art include those features. **This download ends at level 49. Code, Art, Scene, Debug, Assemble and sign-off are locked.** No Demo or Complete build is included. The browser sample is a separate experience.

## What still needs testing

Please try resizing, switching away and back, using a controller, reopening a saved board and rewinding during play. On macOS 15.6, dragging while the system screen recorder is active is still unconfirmed. We also need physical Linux graphics feedback. Tell us your OS, build, level and reproduction steps in [Discord](https://discord.gg/97nmsJGv78). Review any Feedback ZIP before posting.

© 2026 Dream Rocket Design
