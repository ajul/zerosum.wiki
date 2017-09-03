# The paper

[Balancing Zero-sum Games with One Variable per Strategy](http://www.cs.cornell.edu/~ajul/zerosum/)

# Python

This is the primary implementation.

## `zerosum.balance` package: The core functionality

This package contains the core functionality of defining handicap functions and performing the optimization that finds the balancing handicaps.

## Base classes

* [[zerosum.balance.base]]

The `base` module contains the base classes. Implementing a handicap function is done by extending one of these base classes. See the above page for details.

### Specific handicap functions

The following specific handicap functions are implemented:

* [[zerosum.balance.hazard]]
* [[zerosum.balance.lanchester]]
* [[zerosum.balance.logistic]]
* [[zerosum.balance.multiplicative]]

Note that the concrete classes (e.g. `MultiplicativeBalance`) are imported directly into the parent `zerosum.balance` package, so it is not necessary to import the specific modules; they may be accessed as e.g. `zerosum.balance.MultiplicativeBalance`.

## `examples` package

Example scripts presented as Jupyter notebooks.

From the paper:

* [Pok&eacute;mon](https://github.com/ajul/zerosum/blob/master/python/examples/pokemon.ipynb)
* [Super Street Fighter 2 Turbo](https://github.com/ajul/zerosum/blob/master/python/examples/super_street_fighter_2_turbo.ipynb)
* [Warhammer 40,000](https://github.com/ajul/zerosum/blob/master/python/examples/wh40k.ipynb)

Additional examples:

* [Hazard](https://github.com/ajul/zerosum/blob/master/python/examples/hazard.ipynb)
* [Pok&eacute;mon with dual-type defenders](https://github.com/ajul/zerosum/blob/master/python/examples/pokemon_dual_defender.ipynb)

## Other packages and modules

* [[zerosum.excel]]: Microsoft Excel integration via user-defined functions (UDFs). Requires `xlwings`. Unfortunately this only works on Windows.
* `zerosum.function`: Primarily useful for `zerosum.function.ReciprocalLinearRectifier()`, used to enforce positivity constraints on the handicaps.
* `zerosum.nash`: Determines the Nash equilibrium of a game using linear programming.
* `tests`: Unit tests.

# `gs` (Google Apps Script)

This contains a Google Apps Script implementation of Sinkhorn's algorithm, which computes handicaps for a multiplicative handicap function. An example Google Sheet running this script can be found [here](https://docs.google.com/spreadsheets/d/1qLhMrUB4KQmgUra4EL6dXGb-rVjnJznIQoQ3z6gV60o); make a copy to play around with it.

This does not implement any of the other handicap functions.