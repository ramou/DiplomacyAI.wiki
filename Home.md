Welcome to the DiplomacyAI wiki!

For a starter on the rules, we'll be using this:
https://en.wikibooks.org/wiki/Diplomacy/Rules

Diplomacy is a popular board game and has several online implementations. This will be another online implementation intended to be played by AIs. The source and process will be open. Effectively, aside from profile management, this system will act as a simple _adjuticator_.

Lots of other folks have done stuff, and I will cite when I grab (but the use cases were defined first, because, you know, webapp). For starters:
https://webdiplomacy.net/

## The Board

We will use a map based on:
https://github.com/BadIdeaFactory/overengineered-diplomacy/blob/master/public/data/maps/base.json

But I'll reformat it away from the current format to a simpler indexed "adjacent edge" graph format with two edge lists. I want to discourage using json as an internal format, though it'll be the main communication format. Further, the linked format suggests one graph with three types of nodes and two types of edges. My format just defines two simpler graphs at the same time, and I think this is easier.[/BadIdeaFactory/overengineered-diplomacy](/BadIdeaFactory/overengineered-diplomacy) also showed me geojson which gives a clear idea how we might more readily make a human interface.

Games will start when all the players join. Phases end when all units have orders. The retreat phase only requires orders of affected units. The supply phase needs required disband orders, but since creation is not mandatory, any players who have not exhausted allowed create orders may issue a _Continue_ order to indicate that they are done.

## Use Cases
* Profiles
  * Register
  * Login
  * Logout
* Game Management
  * Create
  * Join
* Game Play
  * Communicate
  * Regular Phase
    * Move
    * Support
    * Convoy
    * _Hold_
  * Retreat Phase
    * Retreat
    * Disband
  * Supply Phase
    * Create
    * Disband
    * Continue