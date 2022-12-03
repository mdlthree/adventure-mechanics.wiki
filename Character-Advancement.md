In the game we have two ways to progress or improve roll outcomes. Either directly with value (like more strength or better damage weapons or spells) or with a higher chance to hit. In Fantasy AGE there is both the concept of advancements and experience. Your spend earned experience to gain a level which in turn grants you advancements to increase specifically your abilities. The original rules did have increase advancement costs for ability scores above 5, however those costs seemed to be based on human intuition and not a more rational framework. Using the results of [[Action Value Analysis]] we can build a better advancement table that takes into account the probability distribution of the 3d6 roll.

One of the important assumptions of this framework is how abilities and focuses contribute to the rolls. It ended up being much easier to analyze when focuses are only applied to the test roll and abilities are only applied to the value roll. One reason for this change is that abilities have a large numerical range which was larger than the range of the 16 number in the 3d6 roll. It also felt like it could be an unbounded number, which makes it work. When we exclude it from the test roll, the focus is able take it's place, increase it's range and play a roll in modelling skill.

The second important aspect is how chance to hit and value are related under the 3d6 probability curve. I wanted to understand the optimal investment decisions in order to guide design. The result is the value mod table which tells you when that decision is best. Using that table we can accurately price focuses as compared to abilities. Hence the abilities are a simple linear improvement while to focuses are non-linear and cost more per improvement in order to balance their investment and promote more investment in abilities.

# Ability Advancement
Ability advancement is a straight forward formula. Each increase cost one advancement. Strictly speaking an ability score of zero costs 5, I offset all costs by 5 so that the zero row lines up. There is no reason to have an upper limit with this linear scale.
| Ability | Total Advancements | 
| :--: | :--: | 
| -3 | -3 | 
| -2 | -2 | 
| -1 | -1 | 
| 0 | 0 | 
| 1 | 1 | 
| 2 | 2 | 
| ... | ... | 
| n | n | 
| ... | ... | 

# Focus Advancement
The focus advancement table is created by mapping all abilities from -5 to 210 and figuring out the optimal focus for each value. Then I count how many advancements use a particular focus to be optional. The focus cost is the some of those. Additionally instead of value a focus of zero cost 5 we offset all costs so it can be zero instead. This is numerically equivalent. The range of focus could technically be from -8 to +7. The lower values all round to similar values, while the +7 only has one optimal value of 215 and higher which is either a cost of one or infinity and as such I cap the focus to +6 to ignore that extreme.
| Focus | Total Advancements | Incremental Advancements | 
| :--: | :--: | :--: | 
| -3 | -3 | - | 
| -2 | -2 | 1 | 
| -1 | -1 | 1 | 
| 0 | 0 | 1 | 
| 1 | 2 | 2 | 
| 2 | 7 | 5 | 
| 3 | 14 | 7 | 
| 4 | 48 | 34 | 
| 5 | 129 | 81 | 
| 6 | 210 | 81 | 

# Optimal Advancement Strategy
The idea by using the optimal focus/value approach is that the player spend equal advancements on focus and abilities so their overall value is maximized. The cost of higher level focuses gets expensive quickly but for a good reason, the player should be maximizing value by improving abilities instead.

# Experience Implementation
A GM needs to only figure out how much XP per advancement they need to award and the advancement costs will keep everything balanced for relative cost. I would recommend deciding how much XP for an average encounter (Fantasy AGE uses 250 XP) and how many average encounters should be rewarded with a level up. Let's say you wanted 4 average encounters per level up at 250XP per encounter, then you want each advancement to cost 1000 XP.

To match better the Fantasy AGE (and other AGE) way you would likely want to award two advancements (since you originally get one ability advancement and one focus advancement) and one opportunity to select a new skill/spell/talent/specialization. Skills or spells or etc don't have an additional cost at the moment (more research to come, but perhaps they stay "free" but an additional one is chosen when ever an advancement is purchased).
Another thing to note is that Fantasy AGE awards about two advancements per level (one ability and one focus). Since there are many things a player may want to advance, take that into consideration as well. For the previous example you may reduce the advancement cost to 500 XP.