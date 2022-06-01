
# Background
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

# Optimizing or Balancing Success and Value Modifiers
One of the fundamental questions this framework answers in figuring at what values the success and value modifiers are equivalent. This question arises during character advancement where the player if faced with a choice of increasing the chance to succeed or the amount of value generated on a successful roll. That decision can be modeled with a fairly simple equation:

_T(N-1)*(x-1) = T(N)*(x)_

Where:
* T(N) is the chance to succeed at a particular target number (ie TN11)
* (x) is the average of the value roll (or flat value)
* T(N-1) is the chance to succeed if you have a single additional success roll modifier (modifiers reduce the effective target number)
* (x-1) is the value roll minus a single additional value modifier

## Example Optimal Modifier Balance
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

## Action Modifier Value Table
 | Mod | % | Opt | RND Opt | 
 | :--: | :--: | :--: | :--: | 
 | -7 | 0.46 | 1.3333 | 1 | 
 | -6 | 1.85 | 1.6667 | 1 | 
 | -5 | 4.63 | 2 | 2 | 
 | -4 | 9.26 | 2.3333 | 2 | 
 | -3 | 16.2 | 2.6667 | 2 | 
 | -2 | 25.93 | 3.24 | 3 | 
 | -1 | 37.5 | 4 | 4 | 
 | 0 | 50 | 5 | 5 | 
 | 1 | 62.5 | 6.4 | 6 | 
 | 2 | 74.07 | 8.619 | 8 | 
 | 3 | 83.8 | 13.0667 | 13 | 
 | 4 | 90.74 | 20.6 | 20 | 
 | 5 | 95.37 | 35.3333 | 35 | 
 | 6 | 98.15 | 71.6667 | 71 | 
 | 7 | 99.54 | 216 | 216 | 

_RND Opt is rounded down to the nearest whole number since the analysis is done by trading a value and modifiers in whole numbers. The character progression system does not award fractional bonuses._

This value table lays out the optimal advancement decision for all 3d6 outcomes. The simplest way to read it is to focus on the modifier column and the RND Opt (round optimal) column. This table will be used to price upgrade for focus upgrades. It is also used to anchor the action economy using the TN11 optimal value.

## Pricing of modifiers with XP
In the game we have two ways to progress or improve roll outcomes. Either directly with value (like more strength or better damage weapons or spells) or with a higher chance to hit. That is where the Mod and Mod Value columns are used. In order purchase we need to trade XP for the upgrade. To do this we look for an interesting constant that we can multiply against the rounded optimal value. You can pick your own if you want but here is what I suggest based on some experiments.

I like using a base XP multiplier of 200. I like it for a few cosmetic reasons. Numerically they are all properly related by the math and the multiplier doesn't change that relationship.
* it is a factor of 100 which makes the resulting numbers look nicer with the zero last digit
* it is a factor of 2 which makes all numbers even and that is pleasing as well (like the 13 turns into a 2600)
* it creates three tiers that are differentiated but the number of digits. The negative modifiers are in the 100s, zero to five are in the 1000s, and 6 and 7 are in the 10000s.

The base of 20 can also be applied to purchasing ability score improvements. In this framework we have separated ability scores and focus modifiers. This makes ability score much less powerful which makes them cheaper. I would recommend two ways to price abilities.

### Ability Score Pricing (Constant)
The price of an ability score is 200*5 + 200*Score. The centers the value of a TN 11 ability of 5 to the ability score of zero. That is where the 100 comes from. This puts the minimum ability score at -5, which costs zero. Every ability score increase costs a constant 20 XP.

## Modifier XP Price Table
 | Mod | Total XP | Inc XP | 
 | :--: | :--: | :--: | 
 | -8 | 20 | 20 | 
 | -3 | 40 | 20 | 
 | -2 | 60 | 20 | 
 | -1 | 80 | 20 | 
 | 0 | 100 | 20 | 
 | 1 | 120 | 20 | 
 | 2 | 160 | 40 | 
 | 3 | 260 | 100 | 
 | 4 | 400 | 140 | 
 | 5 | 700 | 300 | 
 | 6 | 1420 | 720 | 
 | 7 | 4320 | 2900 | 

# Effort in a Roll
While finding the optimal value of a TN11 is great and all, another natural place to start figuring out the 3d6 action is by thinking of how rare or how many times you need to roll before you succeed with a given target number (TN). To figure this out you need to understand that the underlying probability of succeeding at a die roll is a geometric distribution. That distribution models how many rolls are needed before the first success which is the mean of the geometric distribution. The formula for the mean is 1/x where x is the probability of success. Going back to TN11 where there is a 50% of success, there is a mean of 1/0.5 or 2 for the average number of rolls until your first success. This is a pretty intuitive result. We can extend that to the whole 3d6 die space easily. Overall this represents the effort or rarity of a certain TN action (unmodified).

Before continuing we will stay on the TN11 discussion and now put the optimal value of 5 with this geometric mean of 2. We would like these numbers to be the same so we can know exactly the perfect effort and know the underlying value. We can set up the equation to find the relation between the two number 5 and 2 in a multiplicative sense.

_2*x = 5_

_x = 2.5_

This can mean that 2.5 is the base action value of the 3d6 roll. We have calculated it based around TN11 as that maps to a pure unmodified roll. Thus a guarateed action (TN3/100%) has a value of 1*2.5 = 2.5. An impossible action (TN18/0.46%) has a massive value of 2.5*216 = 540. Every action essentially bets 2.5 value on a roll, and you will get back your odds in return if successful. In the long run the bets will be fair and do not make extra, or lose extra.

## Action Value Table

 | TN | % | Rolls | Value | RND Value | 
 | :--: | :--: | :--: | :--: | :--: | 
 | 3 | 100 | 1 | 2.5 | 2.5 | 
 | 4 | 99.54 | 1.005 | 2.5125 | 2.5 | 
 | 5 | 98.15 | 1.019 | 2.5475 | 2.5 | 
 | 6 | 95.37 | 1.049 | 2.6225 | 2.5 | 
 | 7 | 90.74 | 1.102 | 2.755 | 3 | 
 | 8 | 83.8 | 1.193 | 2.9825 | 3 | 
 | 9 | 74.07 | 1.35 | 3.375 | 3.5 | 
 | 10 | 62.5 | 1.6 | 4 | 4 | 
 | 11 | 50 | 2 | 5 | 5 | 
 | 12 | 37.5 | 2.667 | 6.6675 | 6.5 | 
 | 13 | 25.93 | 3.857 | 9.6425 | 9.5 | 
 | 14 | 16.2 | 6.171 | 15.4275 | 15.5 | 
 | 15 | 9.26 | 10.8 | 27 | 27 | 
 | 16 | 4.63 | 21.6 | 54 | 54 | 
 | 17 | 1.85 | 54 | 135 | 135 | 
 | 18 | 0.46 | 216 | 540 | 540 | 

_RND Value is rounded to the nearest 0.5 as average value of dice rolls is at most 1 decimal place and either 0.0 or 0.5._

## Uses Action Value for a given TN
In the game we want to perform rolls at a given difficulty. How much damage, or healing or otherwise should a difficulty grant? Use the TN and TN Value columns to figure that out. How to calculate the value of an action or spell will be covered eslewhere (soon).


# Useful Rows
There are a number of rows that are not as useful due to the rounding making the values. Also one that is missing technically and while not useful, it serves to complete the table. If we add a -8 value for the focus of 1. This completes the table so there is a value for every outcome of 3d6. While it is not optimal, it is the lowest value as zero would be silly. Regardless we have a full list of 16 elements where the -8 to 7 focus list maps directly to the 3 to 18 value TN list

## Combined Table with Row Labels
 | Row | TN | TN Value | Mod | Mod Value | 
 | :--: | :--: | :--: | :--: | :--: | 
 | 1 | 3 | 2.5 | -8 | 1 | 
 | 2 | 4 | 2.5 | -7 | 1 | 
 | 3 | 5 | 2.5 | -6 | 1 | 
 | 4 | 6 | 2.5 | -5 | 2 | 
 | 5 | 7 | 3 | -4 | 2 | 
 | 6 | 8 | 3 | -3 | 2 | 
 | 7 | 9 | 3.5 | -2 | 3 | 
 | 8 | 10 | 4 | -1 | 4 | 
 | 9 | 11 | 5 | 0 | 5 | 
 | 10 | 12 | 6.5 | 1 | 6 | 
 | 11 | 13 | 9.5 | 2 | 8 | 
 | 12 | 14 | 15.5 | 3 | 13 | 
 | 13 | 15 | 27 | 4 | 20 | 
 | 14 | 16 | 54 | 5 | 35 | 
 | 15 | 17 | 135 | 6 | 71 | 
 | 16 | 18 | 540 | 7 | 216 | 

## Steps to clean up the list
* add row 1 as mentioned
* remove rows 2 and 3 as they repeat the TN and mod values of row 1. We decide to keep row one as it is a boundary value of the 3d6 outcomes
* remove rows 4 and 5 due to the TN value being the same as row 1 and mod values being the same as row 6
* the rest of the table does not have any repeating values for either TN or mod value and the clean up is done.

## Simplified TN Mod Value Table
 | TN | TN Value | Mod | Mod Value | 
 | :--: | :--: | :--: | :--: | 
 | 3 | 2.5 | -8 | 1 | 
 | 8 | 3 | -3 | 2 | 
 | 9 | 3.5 | -2 | 3 | 
 | 10 | 4 | -1 | 4 | 
 | 11 | 5 | 0 | 5 | 
 | 12 | 6.5 | 1 | 6 | 
 | 13 | 9.5 | 2 | 8 | 
 | 14 | 15.5 | 3 | 13 | 
 | 15 | 27 | 4 | 20 | 
 | 16 | 54 | 5 | 35 | 
 | 17 | 135 | 6 | 71 | 
 | 18 | 540 | 7 | 216 | 

# Uses for the TN Mod Value Table
## Action Value for a given TN
In the game we want to perform rolls at a given difficulty. How much damage, or healing or otherwise should a difficulty grant? Use the TN and TN Value columns to figure that out.

## Equivalent Focus Value as Compared to Ability
In the game we have two ways to progress or improve roll outcomes. Either directly with value (like more strength or better damage weapons or spells) or with a higher chance to hit. That is where the Mod and Mod Value columns are used. In order purchase xxxx 


# Analysis Summary
We have two big results of examining the action and the action economy.
1. relative prices between improving damage or value and improving the chance to hit. This means we can create a numerical progression system the reflects the shape of the dice curve which will provide intuitive feedback for making progression choices.
2. A basis to classify actions with an appropriate target number based on the action economy.