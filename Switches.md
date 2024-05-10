Switches enable more complex level design by hiding elements of the game until a condition has been met. Every single player level in Magic Carpet will use one or more switches. 

Broadly speaking, most switches trigger when either:

a) the player moves to a point on the map  

Or

b) the player kills certain creatures

## Edit Switch Tool

You can create Switches using the Edit Switch Tool.

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/37c398ed-fd85-4348-8710-6aa479868f23)

You can use the [Pick from Map] toggle button to select the Entities on the Map that the Switch will trigger: 

![image](https://github.com/thobbsinteractive/MCLevelEdit/assets/19335188/f2bf374d-81f3-4ec1-bb15-2348fe4e4cb0)

You can also use [Select from Table] to tick or untick entities in a table view.

Although there are more uncommon and specific switch types as well.

Creatures, Spells, and Effects can be spawned/triggered by switches.

A switch is defined by its SwiId value. In the editor this is auto-generated, starting at "2" as this must be unique for all switches. All Entities with this Id set in the requisite fields (usually SwiId and also DisId) will be hidden in the game until the linked switch is triggered.

Switches can also be chained together, with other switches set as a pre-requisite to trigger. An example of this would be a switch to trigger when the player goes to one side of the map, and then a second switch that triggers when the player goes to the other side, with the second switch requiring the first switch to be triggered before it can be triggered itself. If a visible switch is configured in this way, it will not be visible until the pre-requisite switch has been triggered first.

To link switches together in this manner, the later switch in the chain needs to have its DisId field set to the Id of the previous switch. In this way it's possible to have large numbers of switches relying on others first, to require the player to complete objectives in sequence. Multiple switches can all require the same initial switch to be triggered to function.

All switches are represented by a circular area on the map. This area determines where switches triggered by entering or exiting its area will fire. The Switch Size field determines the size of this circle of effect on the map. While a size can be set for e.g. Creature switches, this has no effect.

## Switch Types

Type | Notes
-- | --
Hidden   Inside | A hidden switch activated once by   the player moving inside its area
Hidden   outside | A hidden switch activated once by   the player moving outside its area
Hidden   Inside re | A recurring/repeatable hidden   switch activated by the player moving inside its area.
Hidden   outside re | A recurring/repeatable hidden   switch activated by the player moving outside its area.
On   victory | This switch type triggers when the   player completes the level (i.e. hit mana target). Levels 20 and 22 use this.
Death   Inside | The "Death" switch types   don't actually do anything special. They work exactly the same as regular   hidden switches. The intention is that these are two be used when the outcome   of the switch will be bad for the player (i.e. can make them dead!) so that   it is obvious that is what the switch is for in the editor. An example of   this is LEV00025 - lots of Death traps that trigger lethal meteor storms.
Death   Outside |  
Death   inside re |  
Death   Outside re |  
Obvious   Inside | A visible switch that triggers by   the player moving inside its area. Note, this and all obvious type switches   shows a small X at its centre
Obvious   outside | A visible switch that triggers by   the player moving outside its area
Obvious   Inside re | A repeatable visible switch that   triggers by the player moving inside its area
Obvious   outside re | A repeatable visible switch that   triggers by the player moving outside its area
Dragon | These "creature" switches trigger once all creatures of their respective type on the map have been killed. Naturally this one triggers once all Dragons in a level are killed
Vulture | Triggers once all Vultures in a level are killed
Bee | Triggers once all Bees in a level are killed
Worm | Triggers once all Worms in a level are killed
Archer | Triggers once all Archers in a level are killed
Crab | Triggers once all Crabs in a level are killed
Kraken | Triggers once all Krakens in a level are killed
Troll | Triggers once all Trolls in a level are killed
Griffin | Triggers once all Griffins in a level are killed
Skeleton | Triggers once all Skeletons in a level are killed
Emu | Triggers once all Emus in a level are killed
Genie | Triggers once all Genies in a level are killed
Builder | 
Townie |  
Trader |  
Wyvern | Triggers once all Wyyerns in a level are killed
Creature | Triggers once all creatures of all types on the map have been killed |