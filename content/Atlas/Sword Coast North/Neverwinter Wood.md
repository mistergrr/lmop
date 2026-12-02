---
Category: Location
Geography: Forest
Location: Sword Coast North
---
In places, the land's brush grows into dense walls, and trespassers must hew through it branch by branch to gain access to the land's private places. Where the thickets are lighter and natural pathways allow for easier travel, the land's aura is no less menacing. Overhead, the canopy's branches and leaves intertwine into wooden fists, blotting out the sun and transforming the idea of "day" into a memory of brighter, safer domains. Travelers who risk entering this looming forest feel baleful eyes tracking their movements. Despite the warm temperature, a coldness creeps inside their clothing, sending shivers down their spines.

This is Neverwinter Wood. Dark and brutal outsiders journey here to steal power, magic, and lives. Monstrous denizens of this world and others dwell here in shadows, glaring in hatred at ignorant mortals who think to tame the wilds. Here, the bones of ancient civilizations that believed their magic a match for the woods reside as testaments of their folly. And here, the ghosts of such mistakes haunt the edges of this foreign reality, never escaping the winter of their lives.

# The Crags
Lacing through Neverwinter Wood, like a stitch holding together the earth's skin, are the Crags. This series of hills and steppes grows into a small mountain range, terminating in the awesome [[Mount Hotenow]].

But [[Mount Hotenow]] isn't the Crags' only claim to fame. Myths claim that the range's many caves, chasms, and canyons hide paths to the lost dwarven city of [[Gauntlgrym]]. Whether the paths exist or not, the mountains do house the ruins of several of that ancient dwarven city's outposts-as well as their treasures—and the monsters that overran those sites.

# Iceless Waterways
Volcanic heat and [[Mount Hotenow]]'s underground springs ensure that Neverwinter River is true to its name. From its source on the mountain's slopes all the way to the sea, the waterway never freezes. It remains warm on all but the coldest days. The river and its tributaries maintain the woods' balmy temperature, seemingly denying the seasons access to the forest.

Despite their warmth and the prevalence of fish, turtles, and other aquatic life in them, neither the Neverwinter nor three of its four tributaries — the Gibdraw, Berun's River, and Edal's Creek — have spawned tales of river monsters. Only the River Morgur has been associated with such beasts. Such rumours are uncommon, though, and they often differ dramatically in their descriptions.

# Dread Ring
[[Dread Ring]]
# Cradle of Life
![[Cradle of Life]]
# Wildlife
**Large**
- Huge wild boars—fine eating, but often at the price of men's lives.
- Elk, lesser fen deer, and moose.
- Wolves
- Bears, owlbears, dire bears
- [[Ankheg]]

**Small**
- Rabbits, squirrels, red foxes, mice, bats, water rats, prairie dogs, beavers, weasels, and ermines.

**Birds**
- Game birds like the pheasant, grouse, quail, duck, and geese.
- Song birds of all shapes, colours and sizes.

**Fish**
- Salmon
- Pissfish

Ettercap, Displacer Beast, Corpse Flowers, Rot Trolls, Eladrin (any season), Ogre Battering Ram, Ogre Chain Brute, Gnolls - Witherling, Hunter, Flind, Flesh Gnawer, etc, Warlocks of the Archfey, Hags, Blights, Centaur, Dryads, Salamanders, Shambling Mounds, Treant

# 2d6 Encounters
1. **Group of**: (1) goblins, (2) hobgoblins, (3) orcs, (4) bandits, (5) necromancers, (6) [[Uthgardt]].
2. **Pack of**: (1) fungal wolves, (2) shadow spiders, (3) necrophages, (4) hungry boars, (5) deer/elk, (6) grouse.
3. **Solo**: (1) dire bear, (2) owlbear, (3) ankheg, (4) ogre, (5) rot troll, (6) dragon.
4. **NPC**: (1) [[Owlbear Grylls]], (2) merchant, (3) lost adventurers, (4) druids, (5) Rob Boss (painter), (6) Barbas the dog.
5. **Hazard** (d8 damage): (1) forgotten trap, (2) falling tree, (3) mudslide, (4) wildfire, (5) lightning storm  (6) hallucinogenic fog.
6. **Monument**: (1) otherworldly fire pillar (2) runescribed elven domination arch (3) flooded divine ruin, (4) flying earthmote, (5) cracked goblinoid antimagic tower, (6) ancient undead battlefield
# Locations
```base
filters:
  and:
    - 'Category == "Location"'
	- 'list(location).contains(this.file)'
views:
  - type: table
    name: Locations
    order:
      - file.name
	  - geography
      - location
```