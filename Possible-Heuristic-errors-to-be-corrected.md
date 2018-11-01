![Picture](https://user-images.githubusercontent.com/2521843/47876699-d722ea00-de11-11e8-8265-2549674e206a.png)

The screenshot shows one example of a pervasive problem in F#

The parseNumExpr function looks OK, but is missing a closing bracket. This is detected only AFTER the function ends, with error message there that does not easily locatethe missing closing bracket.

Needs fising with heuristics to detect when something like this is probably a missing closing bracket 9and if possible where it is).
