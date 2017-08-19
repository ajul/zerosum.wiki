This module implements a multiplicative handicap function.

# Versus Google Apps Script

This is the same handicap function as the Google Apps Script implementation. However, the optimization algorithm used to solve the balance problem is different. The Google Apps Script implementation uses Sinkhorn's algorithm. Meanwhile, like the other handicap function implementations, this Python multiplicative module uses `scipy.optimize.root` to do its optimization, with default method `'lm'` (Levenberg–Marquardt).