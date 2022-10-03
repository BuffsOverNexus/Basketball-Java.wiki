# How are events calculated?
All events are calculated using three principles:
1. (X) The weighted chance it succeeds
2. (Y) The weighted chance it could fail
3. (Z) Weighted random variation unaffiliated with 1. or 2.
Then, when all are calculated, the weights are attributed into a final calculation to determine the success of the event.
chance of success = (X + Y + Z)%

As an example, given that a guard is attempting a 4-point shot:
1. The guard's chance to make the shot. (60%)
2. The chance the shot gets blocked by the opposing guard. (40%)
3. Random 50/50 chance to obtain more weight. (10%)
Lets assume #1 was successful, #2 was successful, and #3 succeeded. The final weight would be 70%. The reason for this is that #2 works AGAINST scoring, so we simply award the block check by taking away a chance to score.

# Why calculate using weighted percentages?
In the first iteration of this game, solely deciding based on just the guard's chance to score was too powerful. A guard with a 90% chance to score will essentially prevent the game from being competitive because they wouldn't stop scoring.
However, this approach takes other factors into consideration before the final computation. Therefore, it prevents a guard with 90% chance to score.