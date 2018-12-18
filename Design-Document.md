# Overview
In Project Cosmic Commander, players participate in a turn-based race for galactic colonization. Each player starts with a home planet under their control, with basic resource and unit production in place. They must build up cosmic fleets to colonize nearby planets and extend their domain. First player or alliance to control most of the planets in the galaxy wins. If a player loses control of their home planet and has no colonies with the basic infrastructure in place, they are defeated and their remaining colonies are transferred to the conqueror of the home planet.

# Gameplay
## Main Features
* Turn-based gameplay
* Class based system for ships
* Make alliances with other players to create coalition fleets
* Progression -> Starting with rudimentary fleet construction capabilities and research the tech tree to build massive capital ships
* Jump gates -> greatly reduces travel time, but there must be a gate at both the start and destination.
* Dual-layer map -> Plan you grand invasions from the galactic view, and engage the enemy on the system view.

### Turn-based Gameplay
Players take turns. During a given turn, players may move ships, merge ships into fleets, remove ships from fleets, vote on coalition actions, initiate new research and/or construction projects, plan and execute multi-turn invasions, and capture planets.
#### Movement
Tiles may only be occupied by one player. Additionally, only one ship, fleet, or celestial body may exist in a given tile.

All ships have a maximum number of movement points(MP) based on the speed of its class. MP is refreshed to maximum on the start of each turn. All tiles only cost one point to move *to*, but some tiles incur an additional cost when moving *from* them(ex. asteroid fields). Merging into ships into a fleet consumes 1 MP from each ship in the fleet. Once at least one ship is the fleet runs out of MP, that fleet cannot be expanded anymore until the next turn(Coalition fleets obey this rule on a per-player basis). A fleet's max MP is equal to the max MP of the slowest ship in it. However, a fleet's combat strength is equal to the combined strength of its ships, plus class-matchup bonuses, and only uses a single tile(Coalition fleets use one tile for each player).

### Ship Classes
Ranks Legend:
1. Best LoS, Fastest movement, Strongest combat strength, Largest Hanger
2. Great LoS, Very Fast, Very Strong combat strength, Very Large hanger
3. Good LoS, Fast movement, Strong combat strength, Large hanger
4. Average LoS, Average movement, Average combat strength, Average hanger
5. Poor LoS, Slow movement, Weak combat strength, Small hanger
6. Very Poor LoS, Very Slow movement, Very Weak combat strength, Very Small hanger
7. Worst LoS, Slowest movement, Weakest combat strength, No hanger

* Scout -> Average LoS, Fastest movement, Very Weak combat strength, No hanger
* Colony Ship -> Worst LoS, Slowest movement, Weakest combat strength, Very Small hanger
* Cosmic Fighter -> Poor LoS, Very Fast movement, Weak combat strength, No hanger
* Cruiser -> Average LoS, Fast movement, Average combat strength, Average hanger
* Battleship -> Good LoS, Average movement, Strong combat strength, Large hanger
* Dreadnought -> Great LoS, Slow movement, Very Strong combat Strength, Very Large hanger
* Capital Ship -> Best LoS, Very Slow movement, Strongest combat Strength, Largest hanger

### Coalition Fleets
Players can combine their fleets into coalition fleets. All players in the coalition vote on any actions the combined fleet will do; whether traveling, invading, scouting, or disbanding, etc. a majority vote is needed for the coalition fleet to do anything. Votes are given mostly equally, but if one or more players have an especially large stake in the fleet(owns >33% of the fleet's ships), they will be given additional votes.

### Progression
Players start with a single planet(their homeworld or capital). By researching new technologies and expanding their facilities, players will be able to extend farther and farther beyond their neighboring planets and home system. Starting with an initial fleet of a scout and a one colony ship, players must colonize a nearby planet and begin their research.

### Jump Gates
Players can construct massive Jump Gates, to move entire fleets quickly over long distances. Players must either have an entry gate and an exit gate. Any gate can be an exit gate, as long as the player has line of sight to it, but gate entry is restricted to its owner and any coalitions the owner is part of. Gates can be captured like planets.

### Dual-layer Map
Dual-layer grid layout; System Layer (inner grid), Galactic Map Layer (outer grid).
#### System Layer
Map is zoomed in on one Galactic Map tile to show a single system of star(s) and its orbiting planet(s) or empty space. Planet colonization and management is done from this layer, as well as space combat. Due to the inherent movement and rotation in a solar system, this layer will not be a typical grid of polygons.
#### Galactic Map Layer
Map is a broad grid of systems, empty space, and cosmic fleets. Inter-system trade, Empire-scale management, and  inter-system cosmic fleet movement is conducted on this layer. Jump gates are built here as well.
- - -

