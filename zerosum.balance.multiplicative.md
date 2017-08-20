# Description

This handicap function produces payoffs equal to the ratio of the handicaps, times some initial value for each pairwise matchup. 

Unlike the other handicap functions, the multiplicative handicap function is inherently non-symmetric and thus lacks a symmetric version.

## Versus Google Apps Script

This is the same handicap function as the Google Apps Script implementation. However, the optimization algorithm used to solve the balance problem is different. The Google Apps Script implementation uses Sinkhorn's algorithm. Meanwhile, like the other handicap function implementations, this Python multiplicative module uses `scipy.optimize.root` to do its optimization, with default method `'lm'` (Levenberg–Marquardt).

# Background

This was the first handicap function to be conceived of and implemented: multiplication is a common way for game balance parameters to interact, so balancing using this handicap function provides direct recommendations for a variety of cases.

# Examples

* [Pok&eacute;mon](https://github.com/ajul/zerosum/blob/master/python/examples/pokemon.ipynb)
* [Pok&eacute;mon with dual-type defenders](https://github.com/ajul/zerosum/blob/master/python/examples/pokemon_dual_defender.ipynb)
* [Warhammer 40,000](https://github.com/ajul/zerosum/blob/master/python/examples/wh40k.ipynb)