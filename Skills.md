Skills

Each action the player can take will be a skill
Examples:
Slash
Harvest Plant
Harvest Corn
Shear Sheep

When a skill is activated, it will play an animation
Two animations:
Preparing, and Activation

Preparing is played right away.
Example:
Drawing sword back
Kneeling in the garden

Activation is played close to completion.
Example:
Slashing sword - damage is dealt
Standing back up - corn is harvested

Skills might be an abstract class

____________________________
Skill
----------------------------
+name: String
----------------------------
+activateSkill() : void
+getLevel() : int
+getXp() : int
____________________________

Activate skill will play the first animation. This may include moving toward the target.
Once the first animation is done playing, it'll play the second and perform logic to calculate
the effect. It will then award xp on a success and check the levels.

Possible skills:
Punch
Kick
Block
Slash
Stab
Slash (2H)
Bash
Gather Plant
Gather Egg
Gather Corn
Gather Wheat
Process Ore
Process Iron
Process Copper
Process Gold