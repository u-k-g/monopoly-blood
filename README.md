# monopoly-blood

Monte Carlo Monopoly movement simulator written in [Blood](https://github.com/anomalyco/blood), focused on which squares get landed on. No money, rent, or property trading is simulated. The board heatmap below is drawn mathematically by a second Blood program (`board.blood`) that emits SVG from the simulation's output, then rendered to PNG.

## Board landing rates

![Monopoly landing rates board](board.png)

Every number above is **landings per turn**: total landings on that square divided by 5,000,000 simulated turns (seed 42). A landing counts even if a doubles roll or a card immediately moves the piece somewhere else. For example, you actually land on Chance 22 in **3.31%** of turns, even though a turn ends there only **0.91%** of the time (cards and extra rolls move you off).

Tables below show 4 decimal places from exact counts (`stats.csv`); the board labels round to 2 decimal places.

### Top 10 most landed-on squares (all 40 squares)

| Rank | Square | Landings per turn |
|---|---|---|
| 1 | Jail (square 10) | 6.9980% |
| 2 | Illinois Avenue | 3.5614% |
| 3 | GO | 3.4779% |
| 4 | B&O Railroad | 3.4307% |
| 5 | Free Parking | 3.3577% |
| 6 | Tennessee Avenue | 3.3488% |
| 7 | New York Avenue | 3.3384% |
| 8 | Chance (22) | 3.3118% |
| 9 | Reading Railroad | 3.2978% |
| 10 | St. James Place | 3.1782% |

### Top 10 most landed-on properties (28 properties)

| Rank | Property | Landings per turn |
|---|---|---|
| 1 | Illinois Avenue | 3.5614% |
| 2 | B&O Railroad | 3.4307% |
| 3 | Tennessee Avenue | 3.3488% |
| 4 | New York Avenue | 3.3384% |
| 5 | Reading Railroad | 3.2978% |
| 6 | St. James Place | 3.1782% |
| 7 | Pennsylvania Railroad | 3.1607% |
| 8 | Water Works | 3.1566% |
| 9 | Kentucky Avenue | 3.0974% |
| 10 | Electric Company | 3.0953% |

### Every set and each property's landing rate

| Set | Property | Landings per turn |
|---|---|---|
| Brown | Mediterranean Avenue | 2.3939% |
| Brown | Baltic Avenue | 2.4325% |
| Light Blue | Oriental Avenue | 2.5329% |
| Light Blue | Vermont Avenue | 2.5967% |
| Light Blue | Connecticut Avenue | 2.5650% |
| Pink | St. Charles Place | 3.0468% |
| Pink | States Avenue | 2.5759% |
| Pink | Virginia Avenue | 2.8693% |
| Orange | St. James Place | 3.1782% |
| Orange | Tennessee Avenue | 3.3488% |
| Orange | New York Avenue | 3.3384% |
| Red | Kentucky Avenue | 3.0974% |
| Red | Indiana Avenue | 3.0635% |
| Red | Illinois Avenue | 3.5614% |
| Yellow | Atlantic Avenue | 2.9922% |
| Yellow | Ventnor Avenue | 2.9923% |
| Yellow | Marvin Gardens | 2.8836% |
| Green | Pacific Avenue | 2.9941% |
| Green | North Carolina Avenue | 2.9228% |
| Green | Pennsylvania Avenue | 2.7870% |
| Dark Blue | Park Place | 2.4384% |
| Dark Blue | Boardwalk | 2.9432% |
| Railroads | Reading Railroad | 3.2978% |
| Railroads | Pennsylvania Railroad | 3.1607% |
| Railroads | B&O Railroad | 3.4307% |
| Railroads | Short Line Railroad | 2.7164% |
| Utilities | Electric Company | 3.0953% |
| Utilities | Water Works | 3.1566% |

### Non-property squares

| Square | Landings per turn |
|---|---|
| GO | 3.4779% |
| Community Chest (2) | 2.3936% |
| Income Tax | 2.6097% |
| Chance (7) | 2.5904% |
| Jail (square 10) | 6.9980% |
| Community Chest (17) | 3.1150% |
| Free Parking | 3.3577% |
| Chance (22) | 3.3118% |
| Go To Jail | 2.9506% |
| Community Chest (33) | 3.0327% |
| Chance (36) | 2.5851% |
| Luxury Tax | 2.4356% |

## Rules modeled

- **Jail strategy:** stay in Jail as long as possible. Roll for doubles on Jail turns 1 and 2. On turn 3, play a held Get Out of Jail Free (GOOJF) card if held, otherwise pay $50 and move with that roll.
- **Custom jail-escape doubles rule:** rolling doubles to escape Jail moves the token and grants another roll in the same turn (consecutive doubles still chain; three doubles in a row go straight to Jail).
- **Physical 16-card decks:** Chance and Community Chest are Fisher-Yates shuffled ring buffers. Non-held cards go straight back to the bottom. Held GOOJF cards are removed from circulation until used on turn 3, then returned to the bottom.
- **Classic US board and decks otherwise:** Reading Railroad is on Chance (not Community Chest). "Nearest railroad/utility" moves forward around the board. Landing on Go To Jail or drawing a Go To Jail card ends the turn immediately.

## What's in this repo

- `main.blood`: the movement simulator. Runs 5,000,000 turns by default and writes `stats.csv` and `results_5m.txt`.
- `board.blood`: reads `stats.csv` and computes square geometry, color-band placement, heatmap colors, and labels to write `board.svg`.
- `board.svg` / `board.png`: vector and raster board heatmaps.
- `stats.csv`: raw `land`, `roll_end`, and `turn_end` counts for all 40 squares.
- `results_5m.txt`: text summary of the 5M-turn run.

## Running and regenerating

Requires Blood and Clang 16+ (`BLOOD_CC` if clang is not on `PATH`).

```sh
blood test
blood check
blood lint

# Simulate 5,000,000 turns and write stats.csv + stdout report
blood run --release

# Build board.svg from stats.csv (run from the repo root so paths match)
blood run --release board.blood

# Rasterize to board.png (using resvg)
resvg -w 2000 -h 2000 board.svg board.png
```
