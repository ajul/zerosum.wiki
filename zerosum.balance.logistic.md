# Description

This handicap function produces payoffs according to a logistic function whose argument is `row_handicap - col_handicap + offset`, where `offset` is chosen so that when all handicaps are zero the `base_matrix` is recovered. Commonly payoffs represent win rates, and `base_matrix` a matchup chart. 

The logistic handicap function comes in both non-symmetric and symmetric versions.

# Background

This handicap function was inspired by Elo ratings, which originated in chess. A thought experiment is that each player (in the chess case) or each strategy (in our case) has an associated number of marbles. The winner is determined by putting both players/strategies' marbles into a jar, drawing one, and seeing which player/strategy it belongs to. Elo ratings thus correspond to the logarithm of the number of marbles. Handicaps can thus be thought of as encoding a multiplier to the number of marbles a player/strategy has, and likewise the `base_matrix` a multiplier to the row players' marble count depending on the specific matchup.

Unfortunately this model is far from rigorous when it comes to interpreting the handicaps as specific game mechanics that should be changed to achieve balance---there is no good reason to believe that win rates will behave logistically with respect to any particular game balance parameter. As a paper example it was chosen primarily for its simplicity as an example of a bounded, strictly monotonic, one-parameter handicap function.

# Example

* [Super Street Fighter 2 Turbo](https://github.com/ajul/zerosum/blob/master/python/examples/super_street_fighter_2_turbo.ipynb)