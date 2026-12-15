# Square One

Name: Vaibhav Kachhara

Roll number: 260102099

## Approach
Cleaned the data (spellings, impossible ratings, repeated games), then built features from the moves: game habits, openings, material and hung pieces from replaying the board, a text model on the move sequence, and similar-position games. Trained LightGBM with 5-fold cross-validation.

CV MAE: 160.7

Leaderboard MAE: 156.22

## How to run
Open task1/solution.ipynb on Kaggle with the competition data attached and Internet on, then Run All.

## Help used
(Write honestly what helped you, including AI assistance.)
