# Square One

Name: Vaibhav Kachhara

Roll number: 260102099

## Task 1: Chess Elo prediction
Cleaned the data (spellings, impossible ratings, repeated games), then built features from the moves: game habits, openings, material and hung pieces from replaying the board, move-text models, tactics, opening-theory matching against the training games, and rating-range probabilities. Trained LightGBM with 5-fold cross-validation.

CV MAE: 152.2

Leaderboard MAE: 150.21

How to run: open task1/solution.ipynb on Kaggle with the competition data attached and Internet on, then Run All.

## Task 2: Chess bot (bonus)
A classical alpha-beta search bot with a hand-written evaluation, no weights file. See task2/README.md.
