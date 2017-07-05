Welcome to the tekken.js wiki!
# Data Collection
Think of a characters moveset as a collection of nodes. The final goal of this project is to create a website that allows players to browse a characters moveset from either a list or node-network based interface.
## Sorting Nodes
Nodes should be grouped by which state they are associated with, i.e. what state the character has to be in for that move.
* Standing Moves
* Crouching Moves
* While Rising (WR)
* Stance Moves
* Jumping
* Running
* OTG moves (Moves useable from grounded state)
* Misc (all others)

_to start ill just throw them all in Misc_

## What Data?
Each node has a bunch of data associated with it

* Up to 2? Hitbubbles, each with..
   * Startup
   * Active
   * Recovery
   * _Flags_ (throw, unblockable, low/mid/high, limb attachment)
   * _Effect Table_ (What happens to the victim on hit) This has entries for:
   * Character State (Standing, Crouching, While Rising, Side turned, back turned, laying down)
   * Attack State (Normal hit, clean hit, counter hit)
   * Cancels: Each Cancel has:
* Stick/Button Input
* Input Buffer Start/End/Trigger