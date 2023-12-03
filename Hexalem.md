# Feel free to add any comments

Game name : HexaHavens ?

## Overview
It is a turn-based game; only one player plays at a time.  
Each player plays on their own map.

## Game phases

Here will be described all of the game phases

These are mainly described to what the player will see (high-level overview).

### 1) Matchmaking
- Wait for all of the players to connect

### 2) Game start
- Matchmaking stops and the game sets initial values.
- Game start with an empty hexagonal map of 8x8 tiles
- Each player choose an opponent condmened tile, means that nothing can be build on this tile
- 10 tiles are randomly generated (mix of building and destruction tiles)

#### Kind of pieces
1. Building one (to build something on his own map)
2. Destruction one (to revoke, burn, black hole a tile on opponent's map)

### 3) Pick and Place a piece
- Yes, both of these actions are played at once.
- A free tile can be pick each turn
- The player will have a choice of 10 pieces. There are two scenarios that can happen:
1) Player does not take all of the pieces. The turn moves to another player.
2) Player takes all 10 pieces. Afterwards, a new **Legendary** piece will be revealed to them. They can play one more move to place this piece. The turn moves to another player.

### 4) EXTRA: Trade
- Players would have 1 minute to trade with each other.

### 5) Repete step 3 for 10 rounds
- on each new round, all of the pieces are replaced

### 6) Score calculation and reward claiming
- players will claim rewards

## Materials

The following text describes all of the materials present in the game

### Economy
#### 1 - Coins
- Coin are used to buy new tiles
- You start with 10 coins
- Used for buying initial pieces
- Counted as final score

### Tiles

Tiles are the main assets, to be placed by the player. Placing them in the right strategic allows to win over the opponent by forstering more resources and allowing more humans to growth.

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

#### Tiles & Resources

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

#### Tiles & Rarity

Tiles can exist in different rarities, this part is not implemented in the MVP, the rarity allows to add additional perks to the tiles, and possible unique formations to only be built with certain rarities.

### Formations

A formation is a pattern represented in the honeycomb structure of 7 hexagon tiles.

![image](https://github.com/SubstrateGaming/hackathon-2023-winter/assets/17710198/b5d623fa-9bea-49c8-b4c6-0e99d837ca51)




### Building tiles (lvl 1)
Building tiles can be put on the map
At the end of the turn, gain **+1 coin for each building tiles placed on the map**

#### Tree
3 Tree in a raw => a forest is created and animals appears (give one piece more)
![](https://github.com/SubstrateGaming/Hexagame/blob/main/assets/Tree.png)

#### Rock
3 rocks in a raw => create a mountain
![](https://github.com/SubstrateGaming/Hexagame/blob/main/assets/Rocks.png)

#### Water
3 waters in a raw  => create a river
![](https://github.com/SubstrateGaming/Hexagame/blob/main/assets/Water.png)

#### Foot
3 foods in a raw -> create a Farm land
![](https://github.com/SubstrateGaming/Hexagame/blob/main/assets/Food.png)

### Building tiles (lvl 2)

#### Forest

#### Mountain

#### River

#### Farm land