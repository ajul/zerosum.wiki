# The paper

[Balancing Zero-sum Games with One Variable per Strategy](http://www.cs.cornell.edu/~ajul/zerosum/)

# Python

This is the primary implementation.

## `zerosum.balance`: The core functionality

See [[zerosum.balance]] for details. This package contains the core functionality of defining handicap functions and performing the optimization that finds the balancing handicaps.

### Specific handicap functions

The following specific handicap functions are implemented:

* [[zerosum.balance.hazard]]
* [[zerosum.balance.lanchester]]
* [[zerosum.balance.logistic]]
* [[zerosum.balance.multiplicative]]

## Other packages

* `zerosum.function`: Primarily useful for the `zerosum.function.ReciprocalLinearRectifier()`, used to enforce positivity constraints on the handicaps.
* `zerosum.nash`: Determines the Nash equilibrium of a game using linear programming.
* `examples`: Example scripts, including those that correspond to examples from the paper.
* `tests`: Unit tests.

# `gs` (Google Apps Script)

This contains a Google Apps Script implementation of Sinkhorn's algorithm, which computes handicaps for a multiplicative handicap function. An example Google Sheet running this script can be found [here](https://docs.google.com/spreadsheets/d/1qLhMrUB4KQmgUra4EL6dXGb-rVjnJznIQoQ3z6gV60o); make a copy to play around with it.