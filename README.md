# Virtual Dice Gambling Game in C

A command-line interface (CLI) gambling game written in C where players place virtual bets, select a number from 1 to 6, and test their luck against a simulated dice roll with ASCII visual graphics.

## Features
- **Dynamic Balance Tracking:** Tracks wins and losses dynamically starting with a $10,000 virtual balance.
- **Input Buffer Clearing:** Prevents game crashes and infinite loops from invalid inputs.
- **ASCII Art:** Custom terminal visual rendering for all 6 dice faces.

## How to Run

### Prerequisites
Make sure you have a C compiler installed (like GCC).

### Compile & Run
```bash
gcc project.c -o project
./project
