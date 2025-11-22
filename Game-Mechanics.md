**Authors:** Bryan K. Baker Jr.

# Enemies
In *Rogue-Like Algebra*, enemy encounters are part of the flow of the game as they are the primary way of testing a player's skills in both specific quirks of the game as well as an understanding of algebraic concepts learned at the point of the game they are in.

Enemies are present throughout the world as characters that the player will encounter. They are initially non-aggressive idling characters until they notice a player within an enemy-specific aggression (aggro) radius, after which they will pursue the player until either an encounter is initiated by the physical collision of an enemy with the player or the player has exited the enemy's pursing radius (also enemy-specific)

# Enemy Encounter
If an enemy has physically collided with a player, the game will transition into a battle scene with the encountered enemy as the opponent.

*Specific battle mechanics have not been finalized yet*

If the player defeats the enemy in the encounter, they will receive a reward that's proportional to the enemy's importance in both difficulty and context of the game (e.g. harder enemies rewarding more things, enemies with importance to story rewarding specific items)

Should the player lose the encounter, they will be ejected from the battle back into the over world with one less health.