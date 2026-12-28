# MergeMaze

A C++11 terminal puzzle game built by a five-person team for COMP2113. Push numbered tiles through six levels and deliver the exact target value to the flag.

**[Watch the gameplay demo on YouTube (1 min 55 sec)](https://youtu.be/QPH0tSW5Fnk)**

This repository contains the project overview and demo link. The coursework source code, build files and test reports are private.

## How the puzzles work

Push a `1` next to two connected `1` tiles and the three merge into a `3` where the pushed tile lands. If the new `3` connects to two more `3` tiles, the same push produces a `9`. Only tiles that share an edge count.

Later levels make you plan where to spend each tile. In **Pay the Toll**, opening the door consumes a `3`, so you need another `3` for the flag. In **Ice Express**, a tile slides across ice and stops on the first dry square or just before an obstacle. The landing square determines which tiles merge.

## Implementation

- **Undo and redo.** Each push is one command, even when it triggers an ice slide and several merges. Undo and redo move the command between two history vectors using `std::unique_ptr`. Walking leaves the push history intact.
- **Move inspection.** Players can step through a slide or cascade frame by frame without changing the board.
- **Save and replay.** Replaying a completed level preserves the main board, move history and checkpoint. Returning to the campaign restores all three.
- **Terminal display.** Players can switch between text and pixel art during play. The game saves this preference separately from puzzle progress. The team used three AI-generated concept studies as references for the artwork.

## Testing

On 29 November 2026, the team recorded 116 C++ test groups and 37 terminal workflows passing on the CS Academy server with GCC 11.4.0. Two manual keyboard sessions covered saving, loading and resuming a game.

## Team

Yau Ka Hei Alvin, Chan Chin Ting, Chen Sze Ming, Zhengyang Xie and Qian Yifan.
