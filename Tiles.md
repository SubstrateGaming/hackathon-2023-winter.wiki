# Tiles

Tiles are the main assets, to be placed by the player. Placing them in the right strategic allows to win over the opponent by forstering more resources and allowing more humans to growth.

## Variation

There are 8 variations of tiles.

`    public enum TileType`
    `{`
        `Empty = 0,`
        `Home = 1,`
        `Grass = 2,`
        `Water = 3,`
        `Mountain = 4,`
        `Forest = 5,`
        `Desert = 6,`
        `Cave = 7,`
    `}`

## Resources

**Empty**

**Home**
- Primary Resource: Human
The home tile is the only tile that is not being used in formations. The Rarity of the Home tile decides how many Humnans it can take.

**Grass**
- 1. Resource: Food (+1 Food per Round)

**Water**
- 1. Resource: Water (+1 Water per Round)

**Mountain**
- 1. Resource: Stone (+1 Stone per Round)

**Forest** 
- 1. Resource: Wood (+0.5 Wood per Round)
- 2. Resource: Food (+0.5 Food per Round)

**Desert**
- 1. Resource: Gold (+0.5 Goldper Round)
- 2. Resource: Water (-1 Water per Round)

**Cave**
- 1. Resource: Gold (+0.5 Gold per Round)
- 2. Resource: Wood (-0.5 Wood per Round)

## Rarity

Tiles can exist in different rarities, this part is not implemented in the MVP, the rarity allows to add additional perks to the tiles, and possible unique formations to only be built with certain rarities.

## Formation

A formation is a pattern represented in the honeycomb structure of 7 hexagon tiles.

![image](https://github.com/SubstrateGaming/hackathon-2023-winter/assets/17710198/b5d623fa-9bea-49c8-b4c6-0e99d837ca51)
