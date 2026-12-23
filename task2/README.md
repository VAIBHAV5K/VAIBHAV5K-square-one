# Task 2: Chess bot

**Name:** Vaibhav Kachhara  
**Roll number:** 260102099

## Approach
`get_move(fen)` returns one legal move in UCI. The bot is a classical search program with a hand-written evaluation. It uses no neural network, so there is no weights file.

- **Search:** iterative-deepening negamax with alpha-beta pruning, a quiescence search (so it does not stop in the middle of a capture exchange), a check extension, null-move pruning, late-move reductions, and move ordering (best move from the previous depth, captures ordered by victim value minus attacker value, killer moves, history heuristic).
- **Evaluation (centipawns):** material, piece-square tables, a bishop-pair bonus, king safety in the middlegame and king activity in the endgame (blended by how much material is left), and a "mop-up" term that drives the enemy king to the edge when clearly ahead in an endgame, so won positions are converted.
- **Time:** it stops searching after about 0.58 seconds per move (the limit is 1.0 s) and plays the best move from the last completed depth. If anything fails, it returns a random legal move.
- **Draws and memory:** the fifty-move counter in the FEN and repetitions inside the search are scored as draws. The task allows keeping memory between calls, so the bot keeps a small list of positions it has already faced in the current game (cleared after any capture or pawn move, and when a new game starts). It uses this only to avoid repeating positions when it is better and to accept a repetition when it is worse. It is not a knowledge table. Equal moves at the root are shuffled so it does not repeat itself deterministically.

## What it does not use
No chess engine, no opening book, no endgame tablebase, no transposition table or any table of precomputed positions (only the short list of positions seen in the current game described above), no subprocesses, no network, no pickle, and no weights file. The only code outside the standard library is `python-chess` (package name `chess`).

## Training data
None. Nothing is trained; the evaluation weights are hand-set.

## Testing
I played the bot (about 0.58 s per move) against my own stand-ins for the anchor bots, from random four-move openings, alternating colours. These are small samples and my stand-ins may differ from the organisers' anchors.

| Opponent (my stand-in) | Result for the bot |
|---|---|
| Random mover | 4 wins out of 4 |
| Greedy (takes the most valuable capture) | 4 out of 4 |
| Material-only minimax, depth 2 | 4 out of 4 |
| Material-only minimax, depth 3 | 4 out of 4 |
| Stockfish limited to Elo 1320 | 3.5 out of 4 |
| Stockfish limited to Elo 1700 | 2 out of 4 |

Stockfish was used only on my own computer to test the bot, never inside the bot.

## Code taken from elsewhere and help used
- The piece-square tables are based on the well-known "Simplified Evaluation Function" by Tomasz Michniewski (Chess Programming Wiki); the exact numbers in my file may differ slightly.
- The search techniques (alpha-beta, quiescence, null move, killer moves, history heuristic) are standard ideas from the Chess Programming Wiki.
- I used Claude (an AI assistant by Anthropic) to help write and test the code and to explain it to me. I ran the tests and can explain how the bot works.
