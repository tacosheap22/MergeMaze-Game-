# MergeMaze

MergeMaze is a C++11 terminal puzzle game. Push and merge number tiles to deliver the target value across six levels. Guided practice introduces the controls, doors and ice.

## Team members

| Name | Student ID |
|---|---|
| Yau Ka Hei Alvin | 3036484795 |
| Chan Chin Ting | 3036525678 |
| Chen Sze Ming | 3036589076 |
| Zhengyang Xie | 3036519978 |
| Qian Yifan | 3036662256 |

## Run on macOS or Ubuntu

Use a C++11 compiler and `make`. The CS Academy server uses GNU `g++`. On macOS, the `g++` command may use Apple Clang. The optional `make test-terminal` suite uses Python 3; Python is not needed to build or play the game.

On the CS Academy server, open the complete-game source directory containing the Makefile. Then check the tools, compile and launch:

```sh
g++ --version
make --version
make
./push-merge
```

`make` reads the included Makefile and runs `g++` with `-std=c++11 -pedantic-errors -Wall -Wextra -O2` and the `include/` header directory. You can also compile directly from the project folder without `make`:

```sh
g++ -std=c++11 -pedantic-errors -Wall -Wextra -O2 -Iinclude src/*.cpp -o push-merge
./push-merge
```

Puzzle Mode starts in plain, monochrome text unless you have saved a different view. Press **V** during play or select **Display** on Home to switch instantly between Text and Pixel Art. The choice is remembered in `mergemaze-settings.conf`, separately from game saves. `--pixels` / `--text` override the remembered choice for one launch. Both views require at least 70 columns by 24 rows; `NO_COLOR` keeps a text fallback.

The game uses C++11, the standard library and terminal facilities. On 29 November 2026, revision `d2bb8cb5` built on CS Academy with GCC 11.4.0. All 116 C++ groups and 37 terminal workflows passed. Two keyboard sessions checked saving, loading and Continue. [Testing report](TESTING_REPORT.md) · [Academy results](verification/2026-11-29-final-academy/results.tsv)

## Puzzle Mode home and progression

- **Start New Game** creates a fresh Puzzle playthrough. Replacing an existing run requires confirmation, defaulting to No.
- **Continue** resumes unfinished main progress. After a completed level, it starts the next unfinished puzzle. After all six puzzles it displays **Continue (All levels completed)** and cannot be selected.
- **Level Select** opens the current/next available puzzle or starts a fresh replay of an earned level. Future levels are locked.
- Replaying an earned level parks the main board, history and checkpoint. **B** returns to that exact progress; Home Continue follows main progression.
- **Tutorial** opens six guided practice rooms with separate progress and in-memory checkpoints.
- **Display: Text / Pixel Art** switches the renderer and remembers your choice; V also works in play and viewers.

Complete all six puzzles to finish the campaign. The game keeps your progress when you switch menus.

## Guided practice and start screens

Text Home uses the **09 Blocky mixed case** MergeMaze lettering. Pixel Home draws compact mixed-case brick and ice lettering with background-coloured spaces. The board uses the same technique to keep pixel cells aligned. Both fit the minimum terminal size.

The Tutorial teaches anchored orthogonal merges, automatic cascades, recovery with push-based undo/redo and S/L checkpoints, move inspection, number doors, and first-dry-tile ice landings. The lessons use the same engine as the campaign. Recovery and inspection rooms require trying their tools before Next unlocks. In **Inspect a Push**, make the upward merge, open H, select **Inspect last move**, then deliver the 3. H opens notes relevant to the lesson and its inspection menu, N advances when complete, and Esc returns to the lesson list. The practice checklist lasts until you leave the tutorial.

Restart T keeps the board visible, hides shortcut legends, and asks **Are you sure you want to restart?** with **No** selected initially. Arrows choose Yes/No; Enter confirms, Y/N choose directly, and Esc cancels. The ordinary legends return afterward.

## Optional Windows build

On Windows, add `g++` to `PATH` and run these commands from the project folder.

```powershell
.\build.ps1
.\MergeMaze.exe
```

`Start-Game.cmd` launches the rebuilt EXE. The learning notes retain a contributor-recorded Windows walkthrough; the final integration was not newly tested on Windows.

## Rules

- Push one number into empty floor. You occupy the number's old square. You cannot pull or push a line of numbers.
- Three or more connected equal numbers merge into one number worth three times their value. Only orthogonal neighbors connect. The whole group is consumed. Merges and cascades happen at the pushed number's final landing square.
- Number door {n}: push exactly n into it. The number is consumed and the door becomes floor.
- Ice (blue / ~): a pushed number keeps sliding while it is on ice. It stops on the first dry square or before a wall, another number, or a wrong-value door. A matching door consumes it. Merges happen at the final landing. The player walks normally.
- In Puzzle Mode, the game animates ice slides at about 100 ms per cell and discards arrow input during playback. A shortcut can finish playback early and then act on the landed board. The complete slide remains one undoable push, and move replay shows its path.
- Ice terrain stays fixed beneath the player and blocks during held blocked-push nudges, in both text and pixel views.
- Completed stages allow walking, with number tiles locked. Undo can reopen a completed stage.

## Puzzle levels

Deliver exactly the target number to the marked flag [G]. The six levels introduce merging, access planning, number doors, ice, and their combination. Each puzzle starts with a fixed set of tiles and allows unlimited pushes.

| ID | Level | Goal |
|---|---|---|
| 1 | First Delivery | Make and deliver 3 |
| 2 | Keep a Way Behind | Deliver 3 without losing access |
| 3 | Open the Passage | Merge through the passage; deliver 9 |
| 4 | Pay the Toll | Spend 3 at the door; deliver another 3 |
| 5 | Ice Express | Slide 3 to the flag |
| 6 | Frozen Passage | Door and ice combined |

Every level has a verified solution. Press E to inspect its initial-board solution in a read-only viewer. C opens Level Select; Esc returns Home.

## Controls and saves

| Key | Action |
|---|---|
| Arrows | Walk / push; held keys repeat steadily and Puzzle direction changes respond immediately |
| U / Y | Undo / redo the last block-changing action; walking is skipped |
| S / L | Set / restore a manual checkpoint |
| T | Restart confirmation (default No); checkpoint and earned completion remain |
| V | Switch Text / Pixel Art and remember the choice |
| C | Level Select |
| B | Return from a completed-level replay to parked main progress |
| N | Next puzzle after a win, or return to main progress from a replay |
| E | View the authored solution (spoilers) |
| H | Help, including the selectable Inspect last move option; returns Home on the finished-playthrough screen |
| Esc | Home / previous menu |
| Q | Quit |

To inspect the latest accepted move, open **H**, select **Inspect last move** with Up/Down, and press Enter. The option is disabled when no recorded move is available. Left/Right steps through its frames; Space advances. Esc closes the viewer back to Help, and Esc again returns to play. Inspection is read-only. There is no player-facing Preview feature; P and R (including uppercase) have no action.

After completing all Puzzle levels, the shortcut legends are replaced with **ALL levels completed! press H to go back home** in both views. H returns to Home from this screen; ordinary level wins, isolated replays and tutorials retain their usual controls. Walking is still allowed after completion. M has no navigation action.

Puzzle autosave uses **mergemaze-saves/playthrough.pm**. Autosaving accepted actions updates Continue without moving the S checkpoint. L restores that checkpoint and autosaves the restored branch. The plain map keeps the same size and position during inspection.

Existing current-version playthrough files load directly. If no playthrough file exists, older Puzzle per-level saves are imported without deleting the originals. An existing playthrough is authoritative, so New Game never revives old level copies. A run that completed the original four levels continues into the new ice puzzles, Levels 5 and 6.

The command interface (`--commands`) is available for scripts. Accepted changes autosave. `resume` loads the exact active session, including a replay; `back` returns to main progress. Named imports must match the active Puzzle level. `--mode puzzle` remains accepted and resumes saved progress, while `--level N` explicitly selects a level (or starts a diagnostic level in an empty save directory). Removed mode names and level IDs are rejected; tutorial rooms are accessed through Home, not command-line level selection.

On `quit` or end-of-input, command mode retries any unsaved progress. If that final save fails, it prints a warning and returns exit status 1 so scripts can detect the failure. A successful retry returns exit status 0.

## Build and check

```sh
make
make test
make test-terminal
```

`make test` runs C++ suites for title art, display preferences, tutorials, core rules, level design, campaign progress, doors, blocked pushes, pixel rendering, mode removal, UI layout and playthrough persistence. `make test-terminal` runs mode-removal, Puzzle terminal, presentation, tutorial, ice-animation and command regressions. Tests use temporary saves; see TESTING_REPORT.md for current results and platform limits.

## Terminal artwork

We chose the Brickworks palette. The game draws bricks, numbers, and ice with coloured terminal cells. The three AI-generated concept studies and earlier previews are design references. See the [current preview instructions](designs/TERMINAL_PREVIEW.md) and [artwork prompts](designs/PROMPTS.md).

## Coursework requirement mapping

| Requirement | Implementation |
|---|---|
| Non-syllabus feature | `Session` transfers ownership of each `MoveCommand` between undo and redo using `std::unique_ptr<Command>`. Virtual calls through `Command` restore the saved state. `TerminalInput` uses RAII to restore terminal settings. |
| Structured data | [game.h](include/game.h) defines the 49-cell board array and vectors that record merge waves and ice-slide steps. The two history vectors hold the latest reversible pushes. |
| Dynamic memory | In [session.cpp](src/session.cpp), each successful push allocates a MoveCommand. Its unique_ptr moves between undo and redo histories. Clearing a history destroys the commands it owns. |
| File I/O | [playthrough.cpp](src/playthrough.cpp) persists the main run, replay and checkpoints. [session.cpp](src/session.cpp) serializes and validates individual sessions. [preferences.cpp](src/preferences.cpp) saves the text or pixel display choice separately. |
| Multiple files | include/ declarations, src/ implementations and main.cpp, assembled by Makefile |
| Menus and practice | Puzzle campaign, isolated guided tutorial, Level Select, Help with move inspection, and checkpoints |
| Self-learning notes | [Learning materials](LEARNING_MATERIALS.md) |
| Testing and AI log | [Testing report](TESTING_REPORT.md) and [AI usage declaration](AI_USAGE.md) |
| External header libraries | None used |

## Video Demonstration

[Watch the MergeMaze demo](https://youtu.be/QPH0tSW5Fnk)
