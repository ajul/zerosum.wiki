# Description

This handicap function is similar to the [[Lanchester|zerosum.balance.lanchester]], with two sides fighting until one is eliminated. However, the effect of the handicap (cost) is different: instead of each side being able to afford a quantity of units inversely proportional to cost, each side gets one unit, and payoff is cost of damage dealt minus cost of damage received. As such, the handicaps thus do not affect which side wins, or by how much, but rather the cost of doing so. Also, the possible payoffs are unbounded.

The Hazard handicap function comes in both non-symmetric and symmetric versions.

# Background

This handicap function was taken from a [talk](https://www.hazardoussoftware.com//docs/christopher-hazard/cjhazard_TGC_2010_04_07.pdf) by Christopher J. Hazard. 

Hazard, C. J. 2010. What every game designer should know about game theory. Triangle Game Conference. Raleigh, North Carolina

# Example

* [Hazard](https://github.com/ajul/zerosum/blob/master/python/examples/hazard.ipynb)