## Map
![mapjpg](https://github.com/SCCapstone/turn-based-rpg/assets/69981530/f2b6129c-4612-4ee8-ac06-6e748e907170)

This is the world map for the game. 

The player character is represented by the small character holding a spear in the bottom right. This map will be traversed by clearing one node and then moving to an adjacent node, but cleared nodes can be traversed freely. 

The black circles represent "generic nodes" which when interacted with will load a small area for the player to walk around in. These areas will contain small interactions, such as some enemies to fight, or a traveling merchant to trade with.

The non-player icons on the other nodes represent larger areas for the player to explore. These areas will contain more substantial things - a town to provide the characters some respite, a dangerous cave leading through mountains, an abandoned castle taken over by a powerful enemy, etc. Story events, major exploration, and battles with powerful enemies will take place in these areas.

## Town
![town](https://github.com/SCCapstone/turn-based-rpg/assets/69981530/32e48476-020b-4b93-9bb4-04bf89c4d6d9)

Upon interacting with a town node on the map, the player will be presented with a screen similar to this.

The player is represented by the character in the center of the screen. The player will be able to freely move throughout the town, stopping at different buildings and interacting with those living and working in the town.

The top left building, an inn, acts as a rest stop for the player's party of characters. By interacting with the building the party will be able to pay some currency to restore the health and status of all in the party.

The bottom left building, a smithy, will allow the player to buy weapons and armor to equip their party.

The top left building, a magic shop, will sell magic related items and spells. The potion stall directly next to this shop will sell potions that can heal a character's status ailments, restore health points, provide buffs, restore magic charges, etc.

The bottom right building, a church, will allow the party to revive downed (character that has reached 0 health points and cannot fight as a result) characters, bringing them back to full health.

The building directly adjacent to the church, a house, will allow for the player to interact with generic townspeople and gain some lore, tips, or on rare occasions - an item.