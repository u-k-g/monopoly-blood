# monopoly-blood

Monte Carlo Monopoly movement simulator written in [Blood](https://github.com/anomalyco/blood), focused on square landing rates from dice, cards, Jail, and doubles rules (no money, rent, or trading simulated).

## Rules modeled

- **Jail strategy:** stay in Jail as long as possible. Roll for doubles on Jail turns 1 and 2. On turn 3, play a held Get Out of Jail Free (GOOJF) card if held, otherwise pay $50 and move with that roll.
- **Custom jail-escape doubles rule:** rolling doubles to escape Jail moves the token and grants another roll in the same turn (consecutive doubles still chain; three doubles in a row go straight to Jail).
- **Physical 16-card decks:** Chance and Community Chest are Fisher-Yates shuffled ring buffers. Non-held cards go straight back to the bottom. Held GOOJF cards are removed from circulation until used, then returned to the bottom.
- **Classic US board and decks otherwise:** Reading Railroad is on Chance (not Community Chest). "Nearest railroad/utility" moves forward around the board. Landing on Go To Jail or drawing a Go To Jail card ends the turn immediately.

The simulator counts three metrics per square:

- `land`: every square touched, including squares landed on before a card moves the token away.
- `roll_end`: token position after each dice roll once cards resolve (sum equals total dice-pair rolls).
- `turn_end`: token position when the turn ends (sum equals total turns).

## Running

Requires Blood and Clang 16+ (`BLOOD_CC` if clang is not on `PATH`).

```sh
blood run --release
blood test
blood check
blood lint
```

Edit `turns` and `new_sim(seed)` in `main()` in `main.blood` to change the turn count or random seed.

## Sample results (5,000,000 turns, seed 42)

End-of-turn share for the red properties (see `results_5m.txt` for full output):

| Property | End-of-turn share | Landings per turn (any roll) |
|---|---|---|
| Illinois Avenue (24) | 2.9961% | 3.5614% |
| Kentucky Avenue (21) | 2.6216% | 3.0974% |
| Indiana Avenue (23) | 2.5745% | 3.0635% |

Brown landing rates per turn (any roll): Mediterranean 2.3939%, Baltic 2.4325%. Jail occupancy (turns spent in Jail): 11.2638%.
