In the game we have two ways to progress or improve roll outcomes. Either directly with value (like more strength or better damage weapons or spells) or with a higher chance to hit. That is where the Mod and Mod Value columns are used. In order purchase we need to trade XP for the upgrade. To do this we look for an interesting constant that we can multiply against the rounded optimal value. You can pick your own if you want but here is what I suggest based on some experiments.

I like using a base XP multiplier of 200. I like it for a few cosmetic reasons. Numerically they are all properly related by the math and the multiplier doesn't change that relationship.
* it is a factor of 100 which makes the resulting numbers look nicer with the zero last digit
* it is a factor of 2 which makes all numbers even and that is pleasing as well (like the 13 turns into a 2600)
* it creates three tiers that are differentiated but the number of digits. The negative modifiers are in the 100s, zero to five are in the 1000s, and 6 and 7 are in the 10000s.

The base of 20 can also be applied to purchasing ability score improvements. In this framework we have separated ability scores and focus modifiers. This makes ability score much less powerful which makes them cheaper. I would recommend two ways to price abilities.

### Ability Score Pricing (Constant)
The price of an ability score is 200x(Score+5). The centers the value of a TN 11 ability of 5 to the ability score of zero. That is where the 100 comes from. This puts the minimum ability score at -5, which costs zero. Every ability score increase costs a constant 20 XP.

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