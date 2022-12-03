In the game we have two ways to progress or improve roll outcomes. Either directly with value (like more strength or better damage weapons or spells) or with a higher chance to hit. In Fantasy AGE there is both the concept of advancements and experience. Your spend earned experience to gain a level which in turn grants you advancements to increase specifically your abilities. The original rules did have increase advancement costs for ability scores above 5, however those costs seemed to be based on human intuition and not a more rational framework. Using the results of [[Action Value Analysis]] we can build a better advancement table that takes into account the probability distribution of the 3d6 roll.

One of the important assumptions of this framework is how abilities and focuses contribute to the rolls. It ended up being much easier to analyze when focuses are only applied to the test roll and abilities are only applied to the value roll. One reason for this change is that abilities have a large numerical range which was larger than the range of the 16 number in the 3d6 roll. It also felt like it could be an unbounded number, which makes it work. When we exclude it from the test roll, the focus is able take it's place, increase it's range and play a roll in modelling skill.

The second important aspect is how chance to hit and value are related under the 3d6 probability curve. I wanted to understand the optimal investment decisions in order to guide design. The result is the value mod table which tells you when that decision is best. Using that table we can accurately price focuses as compared to abilities. Hence the abilities are a simple linear improvement while to focuses are non-linear and cost more per improvement in order to balance their investment and promote more investment in abilities.

# Ability Advancement
Ability advancement is a straight forward formula. Each increase cost one advancement.


| Focus | Total Advancements | Incremental Advancements | 
| :--: | :--: |  | 
| -3 | -3 |  | 
| -2 | -2 | 1 | 
| -1 | -1 | 1 | 
| 0 | 0 | 1 | 
| 1 | 2 | 2 | 
| 2 | 7 | 5 | 
| 3 | 14 | 7 | 
| 4 | 48 | 34 | 
| 5 | 129 | 81 | 
| 6 | 210 | 81 | 