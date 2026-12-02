---
Category: Location
Geography: Hills
Location: Sword Coast North
---
A range of knolls that runs parallel to the Long Road west of [[Longsaddle]] and has been the target of several meteor showers in recent millennia. The hills are haunted by ruthless barbarian tribes, giving others little reason to visit the area.

Deep in the Starmetal Hills, a group of dwarves devoted to [[Marthammor Duin]] (the dwarven god of explorers, travelers, and outcasts) established the village of [[Twilight Tor]] on the shores of a cold, crystal-clear lake known as *Lake Glorfindar*. Few but the dwarves know of this place. Travelers of good will are welcome, and the stargazing is excellent.

# Geographical Features
The northernmost of the hills was *Twilight Tor*, a name shared by a nearby village on the banks of Lake Glorfindar. The southernmost was *Berun's Hill*. Both provided commanding views of the *Dessarin Valley*, to the north and to the east respectively.

The [[Library of Whispers]] is located somewhere here.

# Encounters
### 2d6 table
1. **Group of**: (1) bandits, (2) gnolls, (3) [[Many-Arrows Orcs]], (4) [[Cragmaws]], (5) harpies, (6) [[Uthgardt]].
2. **Pack of**: (1) wolves, (2) territorial giant goats, (3) necrophages, (4) axe beaks, (5) reindeer/elk, (6) horses.
3. **Solo**: (1) roc juvenile, (2) ogre, (3) manticore, (4) griffon, (5) hill giant herding mammoths, (6) dragon.
4. **NPC**: (1) dwarf miners, (2) merchant, (3) stargazers, (4) [[Lionshield]] caravan, (5) Rob Boss (painter), (6) [[Iarno Albrek|Glasstaff]].
5. **Hazard** (d8 damage): (1) rot grubs, (2) falling rocks, (3) stampede, (4) hail storm, (5) lightning storm  (6) ration-eating pests.
6. **Monument**: (1) battlefield between 1-4, (2) Starmetal meteorite, (3) Elven tower ruins, (4) [[Uthgardt]] stone circles, (5) mammoth carcass, (6) mushroom ring.
## Boons & Discoveries
1 **Animal:** An animal accompanies the adventurers for the rest of this region.
2 **Blessing:** The adventurers receive divine or local favor.
3 **Follower:** The adventurers gain a temporary follower who aids them in some way.
4 **Herbs and Medicinals:** The adventurers find some rare herbs or medicinals.
5 **Route:** The adventurers discover a shortcut, reducing their journey time by 1 day (to a minimum of 1 day).
6 **Secret:** The adventurers learn some rare or secret information.
7 **Shelter:** The adventurers find a cave or other location which can be used as a haven.
8 **Supply:** The adventurers find Supply equal to 1d4 + 1 Supply per adventurer.
9 **Treasure:** These discoveries are either coins, valuables, or magic items.
10 **Other:** Roll on the Unusual Items table.


# 1d12 Encounters
## 1. Other
1. **2d10 Elk** (or reindeer). Not hostile and flee if attacked. **Treasure**. 1% chance per elk of pure gold antlers (250 gp).
2. **2d10 Horses**. Not hostile. Flee if attacked. **Treasure**. Can be tamed and resold.
3. Meteor shower. **Treasure**: Alien tech or iron.
4. Mammoth carcass.

## 2. Battlefield
**Corpses** of 3d10 [[Uthgardt]] barbarians and 1d4 hill giants. 1d12 days ago. Scavengers present if under four days ago.

## 3. Bandits
Bandit captain toughs (*rolled 14*), wearing cloaks and mounted on riding horses. 

1d4 | Attitude
-- | --
1 | Ambush
2 | Frontal attack
3 | Ask for toll (100gp+)
4 | Shaking down civilians

**Treasure**. Each carries a **pouch** with 1d10 x 10 sp. Captain's pouch: 2d10 gp and 1d6 gems worth 100 gp each.

## 4. Orcs

1d4 | Attitude
-- | --
1 |  Prisoners in tow
2-4 | Looking for new home

Prisoners are 1d4 + 2 strongheart halfling commoners belonging to the Woodhew clan. Oldest is feisty old gardener Ollie Woodhew. Orcs set fire to homestead and captured them as they tried to flee. One of the orcs even broke Ollie's favourite walking stick.

**Treasure**. If escort Woodhews back, the halflings reunite with family who avoided capture. Reward: **+1 blowgun**.

## 5. Uthgardt Barbarians
Tribal warriors and an Uthgardt shaman. If twenty or more, add berserkers and a chieftain (berserker with 90 hit points). If daytime, they are hunting wild game; night time, camped.

Use werewolf stats for chieftain and berserkers; chieftain 90 HP. Also give Grey Wolf chieftain 1d4 (_rolled 3_) wolf companions.

## 6. Ogres
1d4 + 1 ogres. Lost and trying to find way home, Grudd Haug (chapter 5, "Den of the Hill Giants"). Loud argument about direction.

## 7. Griffons
2d6 [[Griffon]]s, one dominant with 71 HP. Hunt herd animals, preferring horses.

## 8. Hill Giant
## 9. Manticore
## 10. Stargazers
Commoners

## 11. Ranger
[[Owlbear Grylls]]. Happy to serve as a guide or a source of information. 50% chance riding horse, one or more beast companions, or both.

## 12. Starmetal
Small crater with a meteorite at centre. Weighs 5d6 pounds. Asymmetrical grey rock streaked with veins of metal.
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
      - tags
```