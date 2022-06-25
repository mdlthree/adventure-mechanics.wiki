![ability focus xp](https://user-images.githubusercontent.com/1965573/175792502-a2ee6f82-c181-48b3-972f-ad36f6544c72.png)

In the game we have two ways to progress or improve roll outcomes. Either directly with value (like more strength or better damage weapons or spells) or with a higher chance to hit. That is where the Mod and Mod Value columns are used. In order purchase we need to trade XP for the upgrade. To do this we look for an interesting constant that we can multiply against the rounded optimal value. You can pick your own if you want but here is what I suggest based on some experiments.

I like using a base XP multiplier of 200. I like it for a few cosmetic reasons. Numerically they are all properly related by the math and the multiplier doesn't change that relationship.
* it is a factor of 100 which makes the resulting numbers look nicer with the zero last digit
* it is a factor of 2 which makes all numbers even and that is pleasing as well (like the 13 turns into a 2600)
* it creates three tiers that are differentiated but the number of digits. The negative modifiers are in the 100s, zero to five are in the 1000s, and 6 and 7 are in the 10000s.

The base of 200 can also be applied to purchasing ability score improvements. In this framework we have separated ability scores and focus modifiers. This makes ability score much less powerful which makes them cheaper. The center of the value of a TN 11 ability of 5 to the ability score of zero. This puts the minimum ability score at -5, which costs zero. Every ability score increase costs a constant  additional 200 XP. One downside to this ability pricing method is that you end up with 216 difference prices. We can fix that by switching to pricing focus modifiers as there much fewer numbers.
To start we look at the Simplified TN Mod Value table and look at the TN12 and TN13 values of 6 and 8. Lower than six it is a simple plus one for each TN. However At TN12 it is a jump of 2. We will do the simple thing and say you must pay for both the 7 and 8 value as if there were something in between. Instead of just 1400 XP, we also add the 1600 XP so we have both values paid for. This method builds the following table for focus modifiers.

### Focus Advancement Table
 | New Focus Rating | XP Required | 
 | :--: | :--: | 
 | na | 0 |
 | -8  | 200 | 
 | -3  | 400 | 
 | -2  | 600 | 
 | -1  | 800 | 
 | 0   | 1000 | 
 | 1   | 1,200 | 
 | 2   | 3,000 | 
 | 3   | 11,000 | 
 | 4   | 23,800 | 
 | 5   | 84,000| 
 | 6   | 385,200 | 
 | 7   | 4,176,000 | 

To make the ability advancement table smaller (not 216 rows) we will take the same tiers the focuses create and average the cost of the abilities over the entire tier. Looking at the TN12/13 example as it compares to 2 to 3 ability tier we see that each of those is 1500 xp each, while the gap between TN 12 and 13 would have been 1400 + 1600 = 3000, but divided by two to get the average of 1500 xp each. Numerically equivalent in the long run, but the first half of abilities in the tier being more expensive than if the pure calculation was used, but also the later ones are cheaper too. So it comes out nicely to have a much smaller table.

### Ability Advancement Table
 | New Ability Rating | XP Required | 
 | :--: | :--: | 
 | -5 | 0 |
 | -4  | 200 | 
 | -3  | 400 | 
 | -2  | 600 | 
 | -1  | 800 | 
 | 0   | 1000 | 
 | 1   | 1,200 | 
 | 2 to 3   | 1,500 | 
 | 4 to 8   | 2,200 | 
 | 9 to 15   | 3,400 | 
 | 16 to 30   | 5,600 | 
 | 31 to 66  | 10,700 | 
 | 67 to 211   | 28,800 | 
