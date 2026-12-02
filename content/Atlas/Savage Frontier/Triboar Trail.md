# Encounters
### 2d6 table
1. **Group of**: (1) goblins, (2) hobgoblins, (3) orcs, (4) bandits, (5) necromancers, (6) [[Uthgardt]].
2. **Pack of**: (1) fungal wolves, (2) shadow spiders, (3) necrophages, (4) hungry boars, (5) deer/elk, (6) grouse.
3. **Solo**: (1) dire bear, (2) owlbear, (3) ankheg, (4) ogre, (5) rot troll, (6) dragon.
4. **NPC**: (1) [[Owlbear Grylls]], (2) merchant, (3) lost adventurers, (4) druids, (5) Rob Boss (painter), (6) Barbas the dog.
5. **Hazard** (d8 damage): (1) forgotten trap, (2) falling tree, (3) mudslide, (4) wildfire, (5) lightning storm  (6) hallucinogenic fog.
6. **Monument**: (1) otherworldly fire pillar (2) runescribed elven domination arch (3) flooded divine ruin, (4) flying earthmote, (5) cracked goblinoid antimagic tower, (6) ancient undead battlefield

Distance | Events
-- | --
Close | 1
Far | 2
Very Far | 3

d6 | Encounter 
-- | -- 
1 | RP
2 | RP + Explore
3 | Explore\*
4 | Combat + RP
5 | Combat
6 | Explore + Combat

\*Exploration event (environment and skill challenges)

## Combat
2d6 | Encounter | Variations | Non-combat
-- | -- | -- | --
2-3 | [[Wolf]] | Dire wolves, werewolves | Wounded pup, killed by another beast
4-5 | [[Ghoul]] | Ghast | Evidence of activity
6 | [[Goblin]] | Goblin boss | Retainer, escaping Cragmaw
7 | [[Hobgoblin]] | Alpha boosts atk. rolls | 
8 | [[Shadow Spider]] | Leader with increased hit points and extra damage. | 
9 | [[Ogre]] | 1 | Cooking
10-12 | [[Owlbear]] | Hunting (stealth / DC 15 Perception check or surprised)

## Exploration
1d6 | Encounter
-- | --
1 | Hidden traps (DC 14). Left by Cragmaws
2 | Injured animal
3 | **Grasping Fog**. Muffles sound and limits visibility. Visions of lost memories or old regrets. WIS save determine whether they’re lured off-path.
4 | **Animal Stampede**. DEX save (DC 15) or take 2d6 bludgeoning.
5 | **Wildfire**. Navigate around, or risk taking fire damage (1d6 per round).
6 | **Webbed clearing**. Suspended animal skeletons in web. Cocooned satchel with map.
## Roleplay
d8 | Encounter
-- | --
1 | Travelers in need.
2 | [[M'aiq the Liar]]
3 | **Tell me a story**. Stranger invites to share stories. For each story told, They offer a secret of the woods.
4 | Awakened tree fleeing blight.
5 | **Spore-Speaker Vluk** the myconid that grows prophetic fungi on his back. Eating a cap grants a vision or clue... but they come with side effects
6 | **Sleeping Stone Giant**. Wounded and in deep magical sleep, being tended by a pair of dryads who beg the party not to disturb it.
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