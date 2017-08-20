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