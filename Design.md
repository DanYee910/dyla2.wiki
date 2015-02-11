# Design Doc - Dyla 2

# Story:
- There is a viral zombie outbreak in “the city”. Distrust of government, misleading rumors, and poor reporting leads to a breakdown of social order and widespread infection.
- Water and electricity has stopped, store shelves are empty, people flee the city in droves.
- Those that remain are left to succumb and die alone.
- To halt the spread, anyone attempting to escape the city through the 10 mile killzone will be shot on sight, and the seas are patrolled.  Escape is no longer an option.
- You have taken shelter on an “island” in the middle of the city's urban park
- It is isolated you have escaped the zombies unnoticed, and you have barricaded or destroyed the small bridges connecting you to the rest of the city.
- You have located a couple of small barges and boats to enable you to travel across the water and reach the city.
- Though safe, you are now low on food and must venture into the city.
- Your main objective is to survive and prepare for the coming winter, when you will have little hope of moving around and scavenging supplies.
- You lead a small camp of survivors.  Some must be left behind to tend to camp needs, the remainder must venture out and obtain much needed supplies to keep everyone going.

## Camp attributes
These are a persisting numerical value, higher => better
- morale - win con
- food - win con
- shelter - win con
- tools - Needed to build things

### Building resources
Numerical counter, up and down with salvage and use
- common materials
- uncommon materials
- rare materials

Strings
- recipes

## Party attributes
- attack - value used to defeat zombie encounters, must be higher than zombie number.
- speed - how many actions you get
- scavenge +Z/+I - modifiers to location search

## Win/lose condition
morale, food, and shelter must ALL reach the victory threshold before the last turn of the game.
other lose conditions?  if any of the 3 reach 0 at any point, auto lose.  what are their start values?

## The “party”
actions
- explore deck1 “towards downtown” - you must “fight” the revealed top card, any of the 3 options
- explore deck2 “towards the suburbs” - you must “fight” the revealed top card
- explore deck3 “towards the wharf” - you must “fight” the revealed top card
- discard - discard any unwanted items you found
- return to camp - end of party actions, resolve all remaining item cards.

## The “base”
actions - Unlimited, limiting factor is crafting materials
- craft items using available materials
- end turn

# TURN SEQUENCE
1. Reveal new Event card and carry out the effects listed.
2. Party actions.
3. Base actions.
4. End of turn. Resolve any EoT effects.

# Recipes

Require TOOLS and MATERIALS.  Tools represent the level of equipment and knowledge necessary, materials are costs and are lost.

# Card types:
1. Event cards - revealed at the start of each turn, represent random occurrences that happen, can be good or bad.

2. Location cards - represent different locations throughout the city, with different dangers and rewards.  All locations have 3 choices for the player:
  - smash and grab(green) - takes 1 action, none to minimal fighting, take minimal amount of item cards.
  - quick search(yellow) - takes 2 actions, some fighting, take more item cards.
  - full search(red) - takes 3 actions, heavy fighting, take the most item cards.
Zombies: There will be a random range of zombies for each location action.

3. Item cards - represent things you find from searching locations.  Can be as simple as food or materials to add to camp totals, or more powerful items for the party, camp, tools, etc…  Item variety will correspond to location, items found in the suburbs will be different from items found downtown for example.

## Possible item and event card properties

### One shot effects:
- Morale: +/- number
- Shelter:
- Food:
- Tool:
- Common Materials:
- Uncommon Materials:
- Rare Materials:
- Recipe: string - add to available recipe list, once the recipe it is lost.

### Permanent:
- Find food: +X food per turn
- Attack:
- Speed: + party actions per turn
- Scavenge: +/- zombie(bad!)/item(good!) to locations

# Example card assets:
=========================

## Event cards:
```
Name......................Effect.....................Flavortext.......
Food Spoilage             Food: -2                   Refrigeration is a good thing.
Fix the barricades        Common Materials: -2       The stockade is taking a beating.
It's a beautiful day      Morale: +1                 Things are looking up, hopefully.
```

## Locations cards:
```
Name...............Location...Smashngrab.............Quicksearch...Fullsearch..........
Gas Station        Downtown   Zombies: 0-1/ Items: 1   2-4/2           3-6/5
Candle Shop        Suburbs    0-1/2                    1-4/3           2-5/4
Seafood Grill      Wharf      1-2/2                    2-4/4           3-6/5
Bakery             Suburbs    0-1/1                    1-3/2           2-5/4
```

## Item cards:
```
Name...............Location...Effect....................Flavortext...............
Hammer             Suburbs    Tools: +1                 This will be useful for a lot of things.
Canned Food        All        Food: +1                  Not that tasty, but it'll do.
Fishing Rod        Wharf      Find food: +1             Good thing the fish aren't zombified.
Crowbar            Downtown   Attack: +1                Easy to swing, hits hard.
Broken Bicycle     Suburbs    Recipe: Bicycle           Better than walking!
Metal Detector     Wharf      Scavenge: +0/+1           So much pocket change, and a bottle cap!
```

# Recipes examples
```
Name...............Start....Tools....Materials.............Effect..............................
Bicycle            False    2        Common Material: -2,  Speed: +1
                                     Uncommon Material: -1
Electric Generator False    4        Uncommon Material: -3 Shelter: +2, tool: +1
                                     Rare Material: -3
Solar Panel        False    5        Uncommon Material: -2 Shelter: +1, morale: +1
                                     Rare Material: -2
Ham Radio          False    3        Uncommon Material: -2 Morale: +1
                                     Rare Material: -1
Bat with nails     False    2        Common Material: -2   Attack: +1
Pokey Stick        False    1        Common Material: -2   Attack: +1
Barricade          True     3        Common Material: -3,  Shelter: +1
                                     Uncommon Material: -2
Walls              True     2        Common Material: -4   Shelter: +1
Doors              True     2        Common Material: -2   Shelter: +1 
Windows            True     2        Common Material: -2   Shelter: +1
Plumbing           True     3        Uncommon Material: -3 Shelter: +1   
Roof               True     4        Common Material: -2,  Shelter: +1
                                     Uncommon Material: -3
Heating            True     4        Uncommon Material: -4 Shelter: +1
Wiring             True     5        Rare Material: -2     Shelter: +1
```

