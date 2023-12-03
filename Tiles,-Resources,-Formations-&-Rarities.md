# Tiles

Tiles are the main assets, to be placed by the player. Placing them in the right strategic allows to win over the opponent by forstering more resources and allowing more humans to growth.

## Variation

There are 8 variations of tiles.

* Empty
* Home
* Grass
* Water
* Mountain
* Forest
* Desert
* Cave

## Resources

There are a few resources, that mostly are related to certain tiles and can be acquired in different ways.

* Mana
* Humans
* Water
* Food
* Wood
* Stone
* Gold

## Tiles & Resources

**Empty**
The empty tile has no resources allocated, it only offers a place where a player can allocate a tile.

**Home**
The home tile is the only tile that is not being used in formations. The Rarity of the Home tile decides how many Humnans it can take.
* Primary Resource: Human
* Rarity: limits the max. amount of Humans living in that home.
  *  Normal: 1 Human
  *  Rare: 3 Human
  *  Epic: 6 Human
  *  Legendary: 9 Humans
* Per Round
  * Mana: 1 + (Humans / 3)

**Grass**
* Primary Resource: Food
* Per Round
  * Food: 1

**Water**
* Primary Resource: Water
* Per Round
  * Water: 1

**Mountain**
* Primary Resource: Stone
* Secondary Resource: Water
* Per Round
  * Stone: Needs Humans to Harvest

**Forest** 
* Primary Resource: Wood
* Secondary Resource: Food
* Per Round
  * Wood: Needs Humans to Harvest
  * Food: Needs Humans to Hunt

**Desert**
* Primary Resource: ?
* Secondary Resource: Gold
* Negative Resource: Water
* Per Round
  * Water: -1

**Cave**
* Primary Resource: Stone
* Secondary Resource: Gold
* Per Round
  * Gold: Needs Humans to Harvest

# Formations

A formation is a pattern represented in the honeycomb structure of 7 hexagon tiles.

![image](https://github.com/SubstrateGaming/hackathon-2023-winter/assets/17710198/c07ae79d-9223-4ed5-a837-78a264010622)

TBD

# Rarities

Tiles can exist in different rarities, this part is not implemented in the MVP, the rarity allows to add additional perks to the tiles, and possible unique formations to only be built with certain rarities.
