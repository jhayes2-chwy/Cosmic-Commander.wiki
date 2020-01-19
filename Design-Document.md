# Overview
In Project Cosmic Commander, players participate in a turn-based race for galactic colonization.

# Gameplay Summary
Each player starts with a home planet under their control, with basic resource and unit production in place. They must build up cosmic fleets to colonize nearby planets and extend their domain. First player or coalition to control most of the planets in the galaxy wins. If a player loses control of their home planet and has no colonies with the basic infrastructure in place, they are defeated and their remaining colonies are transferred to the conqueror of the home planet.

## Game Mechanics
* Turn-based gameplay
* Class based system for ships
* Make alliances with other players to create coalition fleets
* Progression -> Starting with rudimentary fleet construction capabilities and research the tech tree to build massive capital ships
* Jump gates -> greatly reduces travel time, but there must be a gate at both the start and destination.
* Dual-layer map -> Plan you grand invasions from the galactic view, and engage the enemy on the system view.

### Turn-based Gameplay
Players take turns. During a given turn, players may move ships, merge ships into fleets, remove ships from fleets, vote on coalition actions, initiate new research and/or construction projects, plan and execute multi-turn invasions, and capture planets.
#### Movement
Tiles may only be occupied by one player. Additionally, only one ship, fleet, or celestial body may exist in a given tile. All ships have a maximum number of movement points(MP) based on the speed of its class. MP is refreshed to maximum on the start of each turn. All tiles only cost one point to move *to*, but some tiles incur an additional cost when moving *from* them(ex. asteroid fields).
#### Fleet Operations
Merging ships into a fleet consumes 1 MP from each ship in the fleet and the merging ship. Once at least one ship is the fleet runs out of MP, that fleet cannot be expanded anymore until the next turn(Coalition fleets obey this rule on a per-player basis). Ships can be removed from the fleet if they have enough MP to move in an adjacent tile, regardless of the Fleet's remaining MP. A fleet's max MP is equal to the max MP of the slowest ship in it, but a fleet's combat strength is equal to the combined strength of its ships, plus class-matchup bonuses, and only uses a single tile(Coalition fleets use one tile for each player).
#### Coalition Operations
Coalitions can vote to take a variety of actions:
* Move a Coalition fleet
* Invade/Defend/Guard a system with a Coalition fleet
* Transfer ownership of one or more colonies(but not homeworlds) between coalition members, either temporarily or permanently
* Transfer control of a colony(but not homeworlds) to the Coalition itself, this does not transfer *ownership* of the colony, but any actions taken by the colony must be approved by Coalition vote. The benefit of Coalition control of a colony is all members of the coalition will count as "owners" if the system is invaded. This prevents the colony from being usurped if there are coalition forces around it, even if the *actual* owner has lost all of his/her defenders.
* Transfer control of a Coalition-controlled colony back it is owner.
* Disband the coalition. If any colonies are controlled by the Coalition when it is disbanded, control is automatically given back to its owner
For details on Coalition Fleets: See Below
#### Tech Tree & Progression
See Below
#### Invading Systems and Capturing Planets
Enemy Systems can be invaded, its planets captured. If a single players owns *all* the planets in a system, that system is considered to be under **Total Control** of the player. If ownership of system's planets are split between two or more players, that system is considered Contested, even if all of those players are part of the same coalition. A system with unowned planets is not considered Controlled, even if the planets that are owned are all owned by one player; these systems are called Partially Controlled systems. Trading within partially controlled system is the  baseline speed for intra-system trading. Trading within Contested systems is 50% slower, while trading within Wholly Controlled systems is 50% faster.

Capturing unowned planets require a colony ship to start a colony. To capture owned planets, the players must either conquer it or receive it via a coalition vote. To conquer a planet, the player defeat all nearby defenders and prevent any ships belonging by the colony's owner from entering a 2-tile radius around the planet it for 5 turns "to usurp control of the colony's government and defenses".


### Ship Categories & Classes
Ships fall into various **classes**, which in turn fall into a few **categories**. The ship categories are: Small Ships, Large Ships, & Support Ships.

Small Ships are limited in scope to the System Layer. They are used for scouting systems, tactical maneuvers in battles, etc. They cannot move across the Galactic Layer on their own. Small Ships are comparatively cheap and should fight in swarms. Small Ships are constructed in squadrons.

Large Ships are able to move across both the Galactic and System Layers. They have hangers for transporting Small Ships across the Galactic Layer, and are true powerhouses of battle. They are constructed individually, and are comparatively expensive.

Support Ships are essentially Large Ships without hangers and combat abilities; thus are considered non-combatants. They have no defenses of their own and should be escorted when possible. Support Ships primarily include Engineering-class ships for repairing other ships and constructing **Cosmic Installations** (such as Jump Gates). Colony Ships are also categorized as Support Ships.

#### Class Comparison
Ranks Legend:
1. Best LoS, Fastest movement, Strongest combat strength, Largest Hanger
2. Great LoS, Very Fast, Very Strong combat strength, Very Large hanger
3. Good LoS, Fast movement, Strong combat strength, Large hanger
4. Average LoS, Average movement, Average combat strength, Average hanger
5. Poor LoS, Slow movement, Weak combat strength, Small hanger
6. Very Poor LoS, Very Slow movement, Very Weak combat strength, Very Small hanger
7. Worst LoS, Slowest movement, Non-combatant (No combat strength), No hanger

* Scout -> Small Ship, Average LoS, Fastest movement, Very Weak combat strength, No hanger
* Fighter -> Small Ship, Very Poor LoS, Very Fast movement, Weak combat strength, No hanger
* Bomber -> Small Ship, Very Poor LoS, Average movement, Weak combat strength, No hanger
* Frigate -> Small Ship, Poor LoS, Fast movement, Average combat strength, No hanger
* Colony Ship -> Support Ship, Poor LoS, Slowest movement, Non-combatant, No hanger
* Engineering Ship -> Support Ship, Poor LoS, Fast movement, Non-combatant, No hanger
* Carrier -> Large Ship, Good LoS, Average movement, Weak combat strength, Largest Hanger
* Cruiser -> Large Ship, Good LoS, Fast movement, Strong combat strength, Average hanger
* Dreadnought -> Large Ship, Great LoS, Average movement, Very Strong combat Strength, Large hanger
* Battleship -> Large Ship, Best LoS, Slow movement, Strongest combat Strength, Very Large hanger

### Coalition Fleets
Players can combine their fleets into coalition fleets. All players in the coalition vote on any actions the combined fleet will do; whether traveling, invading, scouting, or disbanding, etc. a majority vote is needed for the coalition fleet to do anything. Votes are given mostly equally, but if one or more players have an especially large stake in the fleet(owns >25% of the fleet's ships or combined combat strength), they will be given additional votes.

### Progression
Players start with a single planet(their **homeworld** or capital). By researching new technologies and expanding their facilities, players will be able to extend farther and farther beyond their neighboring planets and home system. Starting with an initial fleet of a scout and a one colony ship, players must colonize a nearby planet and begin their research.

### Jump Gates
Players can construct massive Jump Gates, to move entire fleets quickly over long distances. A Jump Gate is required at both the source and destination of a jump. To travel using Jump Gates, players must have LoS to both the source and destination gates. Any gate can be a destination gate, as long as the player has line of sight to it, but gates can only act as source for its owner and any coalitions the owner is part of. Gates can be captured like planets. Jump Gates are constructed by Engineering ships.

### Dual-layer Map
Dual-layer grid layout; System Layer (inner grid), Galactic Map Layer (outer grid).
#### System Layer
Map is zoomed in on one Galactic Map tile to show a single system of star(s) and its orbiting planet(s) or empty space. Planet colonization and management is done from this layer, as well as space combat. Due to the inherent movement and rotation in a solar system, this layer will not be a typical grid of polygons.
#### Galactic Map Layer
Map is a broad grid of systems, empty space, and cosmic fleets. Inter-system trade, Empire-scale management, and  inter-system cosmic fleet movement is conducted on this layer. Jump gates are built here as well.
- - -

