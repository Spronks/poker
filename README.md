# Poker Equity Calculator ♠️♥️♣️♦️

A command-line Python tool that calculates the exact pre-flop win, loss, and tie probabilities (equity) between two No-Limit Hold'em poker hands.

Instead of estimating odds through random simulations, this calculator evaluates **every possible 5-card community board** ($\binom{48}{5} = 1,712,304$ combinations) using Python's `itertools` library to compute exact mathematical equity.

> *Note: This is my first programming project, built from scratch after reading **Python Crash Course**.*

## Features
* **Exact Equity Calculation:** Exhaustively evaluates all 1,712,304 possible runouts from the remaining 48-card deck.
* **Custom or Random Matchups:** Enter specific starting hands or let the program deal random hands from the deck.
* **7-Card Hand Evaluator:** Scores and compares every 7-card combination (2 hole cards + 5 board cards) across all standard poker hand rankings, including kickers and split pots.
* **Zero External Dependencies:** Built entirely with the Python Standard Library (`itertools` and `random`).

## Getting Started

### Prerequisites
* Python 3.x

### Installation & Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/Spronks/poker.git
   cd poker
   ```
2. Run the script:
   ```bash
   python poker.py
   ```

### Input Format
When prompted, enter a hand as **4 consecutive characters** with no spaces (Rank + Suit), or type `rn` to deal a random hand:
* **Ranks:** `A`, `K`, `Q`, `J`, `T` (10), `9`, `8`, `7`, `6`, `5`, `4`, `3`, `2`
* **Suits:** `h` (hearts), `c` (clubs), `s` (spades), `d` (diamonds)

*Examples: `AhKh` (Ace-King of hearts), `JdJc` (pocket Jacks), `rn` (random hand).*

## Example Output
```text
Choose hand A or press rn for random: AsKs
Choose hand B or press rn for random: JhJd
 ['As', 'Ks']: 45.81% 
 ['Jh', 'Jd']: 53.78% 
 Tie: 0.41%
```

## How It Works
1. **Deck Setup & Dealing:** Initializes a 52-card deck and removes the four chosen or randomly dealt hole cards.
2. **Board Generation:** Uses `itertools.combinations(deck, 5)` to generate all 1,712,304 possible 5-card boards.
3. **Hand Scoring:** Combines each player's 2 cards with the 5 board cards and assigns a numerical point score based on hand hierarchy (Straight Flush down to High Card) and kicker values.
4. **Equity Tally:** Compares scores across every board to output win and tie percentages.

## What I Learned
Building this project helped me apply core concepts from *Python Crash Course*, including:
* Designing custom scoring lookup tables with Python dictionaries to rank poker hands and break kicker ties
* Using list manipulation, string slicing, and custom `lambda` sorting to evaluate 7-card hands
* Generating combinatorial search spaces with Python's `itertools` standard library
* Managing deck state and catching duplicate card selections with `try/except` blocks

## Future Improvements
* [ ] Add support for post-flop calculations (entering known flop or turn cards)
* [ ] Optimize hand evaluation speed (e.g., bitwise operations or lookup tables)
* [ ] Support multi-way pots (3+ players)
* [ ] Add input validation for invalid card strings
