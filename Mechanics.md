# Actions
## Action Analysis Background
An action is something that a character wishes to perform. Examples include:
* running or jumping with obstacles
* swing a sword
* cast a spell
* persuasion

These elements usually have a change to fail. Sometimes they are trivial and need just be stated that the character is doing the action. Either way they can be explored with the roll of the dice. A hard task requires a high roll to succeed while a simple task only requires a low roll.

In many games the roll has two components: the roll to succeed and the roll to determine value. In this analysis I will be using a 3d6 roll for chance to succeed. This is most important to model as the target number to roll over needs the probability curve to calculate properly. For the value roll it is enough to use the average roll of any dice combination, as the long term average value is most important to balancing.

One way I will deviate from some games is that any character attributes for the value roll will not be shared with the success roll. Often it is the other way or affects both rolls. However (and I have tried) creating a mathematical model that accounts for stat modifiers for chance to succeed end up extremely convoluted. It was a difficult assumption to drop but once done the math was so much simpler. If you look at many video games stats for success and for value are rarely the same, unless that game was trying to mimic TTRPG rolls.

## Action Components
### Success Roll
The success roll has two components: the base success dice roll and the success roll modifier. The success dice roll for this framework is a 3d6 (3 six-sided dice). In order to succeed at an action you need to achieve combined total of success dice roll and modifier than the target set for the action. In other words:

_3d6 + modifier >= target number_

If the result is greater than or equal the action is successful. If the action is a simple pass or fail test then the action is complete. Otherwise the value roll happens next.
### Value Roll
The value roll is generally used to introduce a second layer of randomness in addition to the success roll. The value may be a static number as well as a dice roll. This component isn't picky about the distribution any roll here as only the average is important. This roll may be a single d6, or d8, or anything really. That roll or flat value is then added to any value modifier. In other words:

_value + value modifier_

The resulting total is applied to the game in a number of ways. In general one or more rolls are performed until the sum of them is higher than a target number. If this was a combat action you would need a total value of damage generated than an opponent has health or hit points.

## Optimizing or Balancing Success and Value Modifiers
One of the fundamental questions this framework answers in figuring at what values the success and value modifiers are equivalent. This question arises during character advancement where the player if faced with a choice of increasing the chance to succeed or the amount of value generated on a successful roll. That decision can be modeled with a fairly simple equation:

_T(N-1)*(x-1) = T(N)*(x)_

Where:
* T(N) is the chance to succeed at a particular target number (ie TN11)
* (x) is the average of the value roll (or flat value)
* T(N-1) is the chance to succeed if you have a single additional success roll modifier (modifiers reduce the effective target number)
* (x-1) is the value roll minus a single additional value modifier

### Example Optimal Modifier Balance
Let's choose 11 as the target number. That means T(11) is 50% or 0.5 and T(11-1) is T(10) or 62.5% or 0.625. We can substitute those numbers and solve for x.

_0.625(x-1) = 0.5x_

_0.625x - 0.625 = 0.5x_

_0.625x - 0.5x = 0.625_

_(0.625 - 0.5)x = 0.625_

_x = 0.625/(0.625 - 0.5)_

_x = 0.625/0.125_

_x = 5_

This means at TN11 and a value of 5, the choice to improve your TN or value by one is equal. However since the incremental value of additional value is always greater with a lower TN (higher chance to hit) the optimal choice is to increase your chance to hit. You would then decide to improve your focus by 1, then you can start stacking value again until the next break point.

The next breakpoint few decision points are as follows:
* At TN11 you increase your chance to hit to TN10 when you have a value of  5 (the above example)
* At TN10 you increase your chance to hit to TN9  when you have a value of  6.4
* At TN9  you increase your chance to hit to TN8  when you have a value of  8.619 or greater (you would probably round up to 6.5, which is the same as a 1d6+3 roll)
* At TN8  you increase your chance to hit to TN7  when you have a value of 13.067 or greater
* At TN7  you increase your chance to hit to TN6  when you have a value of 20.600 or greater

At x-1, this was the point where it was equal to decide invest in hit or value. But beyond x it is suboptimal to invest in value over TN. Thus the decision is that x is the most value TN should support before increasing chance to hit.

## Action Value Table
 | TN | Mod | % | Opt | RND Opt | 
 | :--: | :--: | :--: | :--: | :--: | 
 | 18 | -7 | 0.46 | 1.3333 | 1 | 
 | 17 | -6 | 1.85 | 1.6667 | 1 | 
 | 16 | -5 | 4.63 | 2 | 2 | 
 | 15 | -4 | 9.26 | 2.3333 | 2 | 
 | 14 | -3 | 16.2 | 2.6667 | 2 | 
 | 13 | -2 | 25.93 | 3.24 | 3 | 
 | 12 | -1 | 37.5 | 4 | 4 | 
 | 11 | 0 | 50 | 5 | 5 | 
 | 10 | 1 | 62.5 | 6.4 | 6 | 
 | 9 | 2 | 74.07 | 8.619 | 8 | 
 | 8 | 3 | 83.8 | 13.0667 | 13 | 
 | 7 | 4 | 90.74 | 20.6 | 20 | 
 | 6 | 5 | 95.37 | 35.3333 | 35 | 
 | 5 | 6 | 98.15 | 71.6667 | 71 | 
 | 3 | 7 | 99.54 | 216 | 216 | 

This value table lays out the optimal advancement decision for all 3d6 outcomes. The simplest way to read it is to focus on the modifier column and the RND Opt (round optimal) column. It isn't useful for most of the decimal results and the important part is to upgrade when your value is greater than RND Opt, hence rounding up. This rounding also makes several focus tiers the same, so we can trim it down.

## Focus Value
 | Focus | Value | 
 | :--: | :--: | 
 | -6 | 1 | 
 | -3 | 2 | 
 | -2 | 3 | 
 | -1 | 4 | 
 | 0 | 5 | 
 | 1 | 6 | 
 | 2 | 8 | 
 | 3 | 13 | 
 | 4 | 20 | 
 | 5 | 35 | 
 | 6 | 71 | 
 | 7 | 216 | 

This table will be used to price upgrade for focus upgrades. It is also used to anchor the action economy using the TN11 optimal value.

## Action Economy
The least modified action is the TN11 which is a 50% chance to succeed. We can use this as the base action and use it's optimal value of 5 to base the value of a single action. This offers maximum value to the game.