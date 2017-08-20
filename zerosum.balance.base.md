# Base classes

## `Balance`

This base class contains all the common functionality for balancing using a handicap function. Subclasses should not extend this directly; instead, they should extend one of the other two base classes below.

## `NonSymmetricBalance`

This base class represents non-symmetric games; that is, the row and column players are choosing from different sets of strategies.

## `SymmetricBalance`

This base class represents symmetric games; that is, the row and column players are choosing from the set of strategies. This means:

* Both the row and column player have the same desired Nash equilibrium weights.
* Both the row and column player are constrained to have the same handicap values.
* The payoff matrix is square and skew-symmetric (relative to the desired value of the game) regardless of handicaps.

# Creating a subclass

## `handicap_function`

The core of any subclass is the handicap function itself. Each concrete subclass must implement this method, which computes the payoff matrix based on `row_handicaps` and `col_handicaps`. Note that this might be done after transforming the problem into some canonical form---more on this later.

## `row_derivative`, `col_derivative` (optional)

Optionally, you may provide methods to compute the derivatives of the payoff matrix. Specifically, these should return an array of the same size as the payoff matrix, each element of which is the derivative of the corresponding payoff matrix with respect to the corresponding row or column handicap.

## `rectifier`

This converts the raw optimization variables `x` to (canonical) handicaps. This is generally used when you want to constrain the handicaps to be strictly positive instead of the entire range (-inf, inf). In this case you will probably want to set this to `zerosum.function.ReciprocalLinearRectifier()`. Otherwise it is `None` by default, in which case `x` and the handicaps are the same.

## `decanonicalize` (optional)

You might transform the problem input into some canonical form before solving it. Subclasses may implement this method to transform the result's handicaps and payoff matrix back into a form corresponding to the problem statement.

# Optimization notes

## Optimization variables

* `x` refers to the raw optimization variables that are passed to `scipy.optimize.root`.
* TODO: finalize canonical naming.

## Method

While more exotic optimization methods can provide stronger convergence guarantees, we have elected to use a more off-the-shelf method; namely, we default to [`scipy.optimize.root`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.root.html)'s Levenberg–Marquardt (`'lm'`). Any additional parameters provided to `optimize()` will be passed to this method.