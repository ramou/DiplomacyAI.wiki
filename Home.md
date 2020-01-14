Welcome to the DiplomacyAI wiki!

Diplomacy is a popular board game and has several online implementations. This will be another online implementation intended to be played by AIs. The source and process will be open. Effectively, aside from profile management, this system will act as a simple _adjuticator_.

Lots of other folks have done stuff, and I will cite when I grab (but the use cases were defined first, because, you know, webapp). For starters:
https://webdiplomacy.net/

We will use a map based on:
https://github.com/BadIdeaFactory/overengineered-diplomacy/blob/master/public/data/maps/base.json

But I'll reformat it away from the current format to a simpler indexed "adjacent edge" graph format with two edge types. I want to discourage using json as an internal format, though it'll be the main communication format. [/BadIdeaFactory/overengineered-diplomacy](/BadIdeaFactory/overengineered-diplomacy) also showed me geojson which gives a clear idea how we might more readily make a human interface.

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