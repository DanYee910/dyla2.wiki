# Design Doc - Dyla 2

# Story:
- viral zombie outbreak in “SF”, a phony all-natural cure gains a wide following and efforts to contain the spread are failing through sheer ignorance.  by the time the scope is realized, social order has broken down and the outbreak is out of control.
- because of panic, cutoff of power, supplies, water, food, electricity, most people flee the city
- remainder succumb and die
- the city is cutoff from all sides and isolated, anyone inside left to their fate
- anyone attempting to escape the city through the 10 mile killzone will be shot on sight, and the seas are patrolled.  at this point escape is not an option
- you have taken shelter on an “island” in the middle of the urban park (“stow lake of golden gate park”)
- because it is isolated you have escaped unnoticed, and you have barricaded or destroyed the small bridges connecting you to the rest of the city.
- you have located a couple of small barges and boats to enable you to travel across the water and reach the city.
- you are now low on food and must venture into the city.
- your main objective is to survive and prepare for the coming winter, when you will have little hope of moving around and scavenging supplies.
- you lead a camp of about 5 people.  2 people must be left behind to tend to camp needs, the remaining 3 most venture out and obtain much needed supplies to keep everyone going.

## Camp attributes
- morale
- food
- shelter
- tools - Needed to build things

### Building resources
- common materials
- uncommon materials
- rare materials

## Party attributes
- zombie kill score
- attack
- backpack

## Win/lose condition
morale, food, and shelter must ALL reach the victory threshold before the last turn of the game.
other lose conditions?  if any of the 3 reach 0 at any point, auto lose.  what are their start values?

## The “party”
actions - how many actions? 3 or 4?
- explore deck1 “towards downtown” - you must “fight” the revealed top card
- explore deck2 “towards the suburbs” - you must “fight” the revealed top card
- explore deck3 “towards the wharf” - you must “fight” the revealed top card
- return to camp - end of party actions, all items returned to camp and available for use.

## The “base”
actions - how many actions? Unlimited, limiting factor is crafting materials
- craft items using available materials

# TURN SEQUENCE
1. Reveal new Event card and carry out the effects listed.
2. Cycle all 3 shown locations, if you didn’t go there and want to, too bad.  The zombies have swarmed the place and it’s time to go elsewhere.  Reshuffle all locations and draw again, it is possible to return to the same place.
3. Party actions.
4. Base actions.
5. End of turn.

# Card types:
1. Event cards - revealed at the start of each turn, represent random occurrences that happen, can be good or bad.

2. Location cards - represent different locations throughout the city, with different dangers and rewards.  All locations have 3 choices for the player:
  - smash and grab - takes 1 action, none to minimal fighting, take minimal amount of item cards.
  - quick search - takes 2 actions, some fighting, take more item cards.
  - full search - take 3 actions, heavy fighting, take the most item cards.

3. Item cards - represent things you find from searching locations.  Can be as simple as food or materials to add to camp totals, or more powerful items for the party, camp, tools, etc…  Item variety will correspond to location, items found in the suburbs will be different from items found downtown for example.

4. Zombie cards (if needed) - Zombies, have a single number, you must have enough attack to beat the number or they send you scurrying back to camp with no loot for the turn.  Since it's limited information, may not need these as cards.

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
Gas Station        Downtown   Zombies: 0/ Items: 1   2/2           3/5
Candle Shop        Suburbs    0/2                    1/3           2/4
Seafood Grill      Wharf      1/2                    2/4           3/5
Bakery             Suburbs    0/1                    1/2           2/4
```

## Item cards:
```
Name...............Location..Type......Effect....................Flavortext...............
Hammer             Suburbs   Discard   Tools: +1                 This will be useful for a lot of things.
Canned Food        All       Discard   Food: +1                  Not that tasty, but it'll do.
Fishing Rod        Wharf     Permanent During each Camp Phase,   Good thing the fish aren't zombified.
                                       Food: +1
Crowbar            Downtown  Permanent Attack: +2                Easy to swing, hits hard.
Broken Bicycle     Suburbs   Permanent Pay 2 Common Materials,   Better than walking!
                                       Backpack: +1
```

## Zombie cards:
```
Number....Flavortext..............
1         Only one, we can take him!
2
3
4
5
6
7
8         That's a lot of zombies!
```
