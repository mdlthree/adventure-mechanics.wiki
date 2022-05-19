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

_T(N)*(x) = T(N+1)*(x+1)_

Where:
* T(N) is the chance to succeed at a particular target number (ie TN11)
* (x) is the average of the value roll (or flat value)
* T(N+1) is the chance to succeed if you have a single additional success roll modifier (modifiers reduce the effective target number)
* (x+1) is the value roll plus a single additional value modifier

### Example Optimal Modifier Balance
Let's choose 11 as the target number. That means T(11) is 50% or 0.5 and T(11+1) is T(12) or 37.5% or 0.375. We can substitute those numbers and solve for x.

_0.5x = 0.375(x + 1)_

_0.5x = 0.375x + 0.375_

_(0.5 - 0.375)x = 0.375_

_x = 0.375/(0.5 - 0.375)_

_x = 0.5/0.125)_

_x = 4_

This means at TN11 and a value of 4, the choice to improve your TN or value by one is equal. However since the incremental value of additional value is always greater with a lower TN (higher chance to hit) the optimal choice is to increase your chance to hit. You would then decide to improve your focus by 1, then you can start stacking value again until the next break point.

The next breakpoint few decision points are as follows:
* At TN11 you increase your chance to hit to TN10 when you have a value of  4 (the above example)
* At TN10 you increase your chance to hit to TN9  when you have a value of  5
* At TN9  you increase your chance to hit to TN8  when you have a value of  6.4 or greater (you would probably round up to 6.5, which is the same as a 1d6+3 roll)
* At TN8  you increase your chance to hit to TN7  when you have a value of  8.619 or greater
* At TN7  you increase your chance to hit to TN6  when you have a value of 13.067 or greater
* At TN6  you increase your chance to hit to TN5  when you have a value of 20.600 or greater

This means that the overall value of TN11 with a value roll of 5, is equal to a TN10 with a value roll of 4. Either choice will end up with a average overall roll of 2.5. However the next attribute point you can spend to advance will be more valuable to the TN11 than TN11. That means the overall decision is to invest in value modifier until you get to the break point between your current TN and the next higher. Only then to you invest in success roll.

## Optimal Modifier Balance Table
The following action value table lays out

## Action Value Table
| TN | %Success | Major Action<br/>Value (Lower) | Major Action<br/>Value (Optimal) | Major Action<br/>Value (Upper) |
| :-------------: | :-------------: | :-------------: | :-------------: | :-------------: |
| 3 | 100 | 0 | 1.5 | 1.5 |
| 4 | 99.5 | 1.5 | 1.5 | 1.5 |
| 5 | 98.1 | 1.5 | 2 | 2 |
| 6 | 95.4 | 2 | 2.5 | 2.5 |
| 7 | 90.7 | 2.5 | 2.5 | 2.5 |
| 8 | 83.8 | 2.5 | 3 | 3 |
| 9 | 74.1 | 3 | 3.5 | 4 |
| 10 | 62.5 | 4 | 4 | 5 |
| 11 | 50 | 5 | 5 | 6.5 | 
| 12 | 37.5 | 6.5 | 6.5 | 8.5 | 
| 13 | 25.9 | 8.5 | 9.5 | 13 | 
| 14 | 16.2 | 13 | 15.5 | 20.5 | 
| 15 | 9.3 | 20.5 | 27 | 35.5 | 
| 16 | 4.6 | 35.5 | 54 | 71.5 | 
| 17 | 1.9 | 71.5 | 135 | 216 | 
| 18 | 0.5 | 216 | 540 | 540 |