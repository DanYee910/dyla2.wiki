# Design Doc - Dyla 2

# Story:
- There is a viral zombie outbreak in “the city”. Distrust of government, misleading rumors, and sensational journalism leads to a breakdown of social order and widespread infection.
- Water and electricity has stopped, store shelves are empty, and people flee the city in droves.
- Evacuation attempts stop and the city is quarantined. Anyone attempting to escape the city through the 10 mile barren killzone will be shot on sight, and the seas are patrolled.  Escape is no longer an option.
- You have taken shelter on an “island” in the middle of the city's urban park
- It is isolated so you have escaped the zombies unnoticed, and you have barricaded or destroyed the small bridges connecting you to the rest of the city.
- You have located a couple of small barges and boats to enable you to travel across the water and reach the city.
- Though safe, you are ill equipped and winter approaches.
- Your main objective is to survive and prepare for the coming winter.  Stay sane, build shelter, and stockpile supplies.  Maybe you'll survive long enough to see this whole thing blow over, right?
- You lead a small camp of survivors.  Some must be left behind to tend to camp needs, the remainder must venture out and obtain much needed supplies to keep everyone going.

## Camp attributes
These are a persisting numerical value, higher => better
- morale - win con
- food - win con
- shelter - win con
- Find Food - If you're lucky you can get some food regularly
- tools - Needed to build things

Building resources
- common materials
- uncommon materials
- rare materials
- recipes - a list of recipes

## Party attributes
- attack - value used to defeat zombie encounters, must be higher than zombie number.
- speed - how many actions you get
- recklessness - +X to zombies encountered
- search - +X to items found

# Cards

**Possible item and event card properties**

### One shot effects:
- Morale: +/- number
- Shelter:
- Food:
- Tool:
- Common Materials:
- Uncommon Materials:
- Rare Materials:
- Recipe: string - add to available recipe list, once the recipes used it is lost.

### Affect Permanent Stats:
- Find food: +X food per turn
- Attack:
- Speed: + party actions per turn
- Recklessness: + zombies encountered at locations
- Search: + items found from locations

# Example card assets:

### Event cards:
Revealed at the start of each turn, represent random occurrences that happen, can be good or bad.
```
Name......................Effect.....................Flavortext.......
Food Spoilage             Food: -2                   Refrigeration is a good thing.
Fix the barricades        Shelter: -1,               The stockade is taking a beating.
                          Common Materials: -2,
                          Recipe: Minor Repairs
It's a beautiful day      Morale: +1                 Time for a picnic.
                          Food: -2
Roaches!                  Food: -2                   Kill them with fire!!!
```

### Locations cards:
Represent different locations throughout the city, with different dangers and rewards depending on how you approach them.  All locations have from 1-3 choices for the player:
  - smash and grab(green) - takes 1 action, none to minimal fighting, take minimal amount of item cards.
  - quick search(yellow) - takes 2 actions, some fighting, take more item cards.
  - full search(red) - takes 3 actions, heavy fighting, take the most item cards.
Zombies: There will be a random range of zombies for each location action.
```
Name...............Location...Smashngrab.............Quicksearch...Fullsearch..........
Gas Station        Downtown   Zombies: 0-1/ Items: 1   2-4/2           
Candle Shop        Suburbs    0-1/2                    1-4/3           2-5/4
Seafood Grill      Wharf                               2-4/4           3-6/5
Bakery             Suburbs    0-1/1                    1-3/2           2-5/4
Lighthouse         Wharf      0-1/2                                    1-2/3
Shopping Mall      Downtown                            2-4/4           3-6/6
Car Wash           Suburbs    0-1/1                    1-2/2
Library            Downtown   0-1/2                    2-4/4           3-5/5
Arcade Museum      Wharf      0-1/1                    2-3/3
Autobody shop      Suburbs                             1-2/2           3-4/3
```

### Item cards:
Represent things you find from searching locations.  Can be as simple as food or materials to add to camp totals, or more powerful items for the party, camp, tools, etc…  Some things will be broken and need fixing back at camp.  Item variety will correspond to location, items found in the suburbs will be different from items found downtown for example.
```
Name...............Location...Effect....................Flavortext...............
Hammer             Suburbs    Tools: +1                 This will be useful for a lot of things.
Screwdriver set    All        Tools: +1                 Philips and flatheads!
Canned Food        All        Food: +1                  Not that tasty, but it'll do.
Fishing Rod        Wharf      Find food: +1             Good thing the fish aren't zombified.
Ice chest          Wharf      Food: +1                  Lets you keep a little more food around.
Crowbar            Downtown   Attack: +1                Easy to swing, hits hard.
Broken Bicycle     Suburbs    Recipe: Bicycle           Better than walking!
Broken Solar Panel Downtown   Recipe: Solar Panel       Ripped off of some roof.
Metal Detector     Wharf      Scavenge: +0/+1           So much pocket change, and a bottle cap!
Dried Food Stash   All        Food: +2                  Beef Jerky, Trail Mix, yum!
Board games        Suburbs    Morale: +1                A good way to pass the time.
Plant seeds        Suburbs    Find food: +1             Seeds from a plant nursery.  Grow your own food.
Junk pile          All        Common Materials: +2      There's something to salvage in here.
```

# Recipes

Require TOOLS and MATERIALS.  Tools represent the level of equipment and knowledge your camp needs access to, materials are costs and are lost.
Examples:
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
Bat with nails     True     2        Common Material: -2   Attack: +1
Simple torch       True     1        Common Material: -2   Recklessness: +1, Search: +1
Pokey Stick        True     1        Common Material: -2   Attack: +1
Minor Repairs      False    1        Common Material: -2   Shelter: +1
Major Repairs      False    3        Uncommon Material: -4 Shelter: +2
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

# Setup
You start the game with little more than tents and the clothes on your backs.
### Starting Attributes
**Camp**
```
Morale: 4
Shelter: 4
Food: 4
Tool: 1
Find Food: 0
Common Materials: 2
Uncommon Materials: 0
Rare Materials: 0
Recipes: 1 copy of all "start" recipes
```
**Party**
```
Attack: 1
Speed: 3
Recklessness: 0
Search: 0
```
### Event deck
20(?) random events, when this deck runs out winter hits and you immediately either win or lose.

### Location cards
Shuffle each location pile and reveal the first card.

### Item cards
Shuffle all item cards into 4 different stacks by type: Suburbs, Downtown, Wharf, All.

#Turn sequence

### Event Card
Reveal the top event and carry out it's effects.

### Camp Actions
**Craft**
You can craft any amount of recipes available to you, limited only by your own resources and recipes.

### Party Actions
**Explore locations:**
You can spend up to all of your actions to explore as much as possible, you have 3 locations to choose from.
 - explore deck “downtown” - you must do one of the available options
 - explore deck “suburbs” - you must do one of the available options
 - explore deck “wharf” - you must do one of the available options

Combat:  
If fighting zombies, your Attack must exceed the zombies value.  If successful, obtain the listed number of items.  If you fail, gain no items, lose all items held, and lose all remaining actions.  You get nothing and scurry home.

Find items:  
If you find items from a location, an item card is drawn for each.  The odds of the draw are as follows:
 - 3/6 chance of finding an item of the same location type
 - 1/6 chance of finding an item of "All" location type
 - 1/6 chance of finding an item of each of the remaining 2 types.

Complete location:  
Upon completing an exploration of any location, immediately replace it with the next location card.  It is possible to spend all actions searching through consecutive locations in a single deck.

**Find new locations:**

Zombies are on the move. You MUST draw new locations for all 3 location decks. 

**Discard:**

Select any items you wish to discard, they will have no effect.  When finished, all remaining cards and their effects are resolved.

### End turn

1. Any end of turn effects resolve
2. Check Win/Lose.

**Win/lose condition:**
Morale, Food, and Shelter must ALL reach the victory threshold(**15**) before the last turn of the game.
If any of the 3 reach 0 at any point, you are doing really bad and auto lose.

**Final Score**
How good at surviving are you?  The sum total of(which will be incremented throughout playing the game):  
```
Zombies killed
items found
2pt per recipes crafted
3pt per morale over 15
3pt per food over 15
3pt shelter over 15
tools
3pt per Find food
1pt per 4 common materials left
1pt per 2 uncommon materials left
rare materials left
```