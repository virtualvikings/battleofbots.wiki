To program your strategy, you have to use a special programming language that was created for this app. 
### Statements
**If-statement:** `if (...) ... end` `if (...) ... else ... end`
<br />
**Assignment:** `a = 0` `b = a`
### Expressions
**Conditional:** `a == 3` `b < 1` `c != 0` `d >= c`
<br />Possible operators:
* `==`
* `>=`
* `<=`
* `>`
* `<`
* `!=`
<br />

**Mathematical:** `a + 1` `b / a` `c - b`

### User variables
There are five variables users can assign themselves:
* `a`
* `b`
* `c`
* `d`
* `e`

### Bot variables
The users are able to use stats of their bots, given as variables:
* `DIRECTION` the direction your bot is heading (0 = N, 1 = E, 2 = S, 3 = W);
* `DIRECTION_E` the direction the bot of your enemy is heading (0 = N, 1 = E, 2 = S, 3 = W);
* `HP` the health points of your bot (0 - 10);
* `RANDOM` a random number (0 - 100);
* `TURNS` the current turns that have been played (0 - 2000);
* `X` your x-coordinate (0-9);
* `Y` your y-coordinate (0-9);
* `VIEW_L` that what is left next to your bot (0 = nothing, 100 = enemy, rest = obstacle)
* `VIEW_LF` that what is left in front of your bot (0 = nothing, 100 = enemy, rest = obstacle)
* `VIEW_F` that what is in front of your bot (0 = nothing, 100 = enemy, rest = obstacle)
* `VIEW_RF` that what is left in front of your bot (0 = nothing, 100 = enemy, rest = obstacle)
* `VIEW_R` that what is right next to your bot (0 = nothing, 100 = enemy, rest = obstacle)

### Labels
**Label:** `label a`
<br />
**Goto:** `goto a`

### Combining all elements
`if (a < 3)` `b = b + 1` `if (HP - 3 > d + 1)`