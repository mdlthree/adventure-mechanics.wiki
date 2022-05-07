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
The success roll has two components: the base success dice roll and the success roll modifier. The success dice roll for this framework is a 3d6 (3 six-sided dice). In order to succeed at an action you need to achieve combined total of success dice roll and modifier than the target set for the action. In other words 3d6 + modifier >= target number. If the result is greater than or equal the action is successful

## Action Value Table
| Roll/TN | %Success | Major Action<br/>Value (Lower) | Major Action<br/>Value (Optimal) | Major Action<br/>Value (Upper) |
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
# Minor Actions
asdf