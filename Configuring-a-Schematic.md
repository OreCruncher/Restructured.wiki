Once you have created a schematic and placed it into the =./minecraft/config/restructured/schematics= folder you need to start your client once so that entries in the =schematic.cfg= can be created.  You can then edit the =schematics.cfg= and adjust the settings for the schematic.

**** Schematic.cfg
Each schematic in the =./minecraft/config/restructured/schematics= folder will have an entry in =schematics.cfg= that looks something like the following:

#+BEGIN_EXAMPLE
swineherd {
    # List of biome IDs [default: 24;10;11;0;7;6;16]
    S:biomeList=24;10;11;0;7

    # Treat the biome list as a blacklist vs. whitelist [default: true]
    B:biomeListAsBlacklist=true

    # What chest generation hook to use when filling chests [default: ]
    S:chestContents=swineherdChest

    # The number of stacks to pull from the generation table [range: 0 ~ 2147483647, default: 1]
    I:chestContentsCount=2

    # List of dimension IDs [default: 1;-1]
    S:dimensionList=1;-1

    # Treat the dimension list as a blacklist vs. whitelist [default: true]
    B:dimensionListAsBlacklist=true

    # Options for generation [default: suppressFire;suppressEggs]
    S:generationOptions=suppressFire;suppressEggs

    # The number of blocks below ground the structure extends [range: 0 ~ 2147483647, default: 1]
    I:groundOffset=1

    # Maximum number of this type of structure to have in a village [range: 0 ~ 2147483647, default: 1]
    I:limit=1

    # Chance that a spawner will be preserved when placed [range: 0 ~ 100, default: 15]
    I:spawnerEnableChance=15

    # Relative selection weight for village structure generation [range: 0 ~ 2147483647, default: 10]
    I:villageWeight=10

    # Number of villagers to spawn for the structure (-1 random) [range: -1 ~ 2147483647, default: 1]
    I:villagerCount=1

    # Villager profession: -1 random, 0 farmer, 1 librarian, 2 priest, 3 smith, 4 butcher [range: -1 ~ 4, default: -1]
    I:villagerProfession=4

    # Relative selection weight for world generation [range: 0 ~ 2147483647, default: 0]
    I:worldWeight=0
}
#+END_EXAMPLE
