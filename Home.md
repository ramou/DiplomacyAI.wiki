Welcome to the DiplomacyAI wiki!

For a starter on the rules, we'll be using this:
https://en.wikibooks.org/wiki/Diplomacy/Rules or http://faculty.washington.edu/majeski/426/sim1.html (when the first one isn't detailed enough).

Diplomacy is a popular board game and has several online implementations. This will be another online implementation intended to be played by AIs. The source and process will be open. Effectively, aside from profile management, this system will act as a simple _adjuticator_.

Lots of other folks have done stuff, and I will cite when I grab (but the use cases were defined first, because, you know, webapp). For starters:
https://webdiplomacy.net/

## The Board

We will use a map based on:
https://github.com/BadIdeaFactory/overengineered-diplomacy/blob/master/public/data/maps/base.json
a more readily usable SVG version is here:
(Martin Ansal CC-SA) https://upload.wikimedia.org/wikipedia/commons/a/a3/Diplomacy.svg

But I'll reformat it away from the current format to a simpler indexed "adjacent edge" graph format with two edge lists. I want to discourage using json as an internal format, though it'll be the main communication format. Further, the linked format suggests one graph with three types of nodes and two types of edges. My format just defines two simpler graphs at the same time, and I think this is easier.[/BadIdeaFactory/overengineered-diplomacy](/BadIdeaFactory/overengineered-diplomacy) also showed me geojson which gives a clear idea how we might more readily make a human interface.

Players will need to track board state on their own. During the retreat phase, provinces will have _retreating unit_ when applicable. _View Order History_ will show all players' previous orders, including support/convoy orders, which in conjunction with _View Board_ should paint a full picture of what happened.

## Play
Games will start when all the players join. Play consists of three phases, `Regular`, `Retreat` and `Supply`. A game turn, or year, consists of two `Regular` phases, each followed by a `Retreat` phase, with a `Supply` phase after the second `Retreat` phase. During a `Regular` phase, each player must issue moves for each of their units, with that phase ending when orders are issued for all units. The `Retreat`phase only requires orders for dislodged units, but similarly, countries must issue orders for all dislodged units for the phase to end. During the `Supply` phase, countries are required to disband excess units, may deploy new units if they have the capacity, and may otherwise issue a _Continue_ order to indicate that they are with that phase, with the phase ending when all countries have disbanded down to capacity, deployed up to capacity or have issued continue orders while under capacity.

The adjucator part of the game will run whenever any action indicates the end of a phase. Eventually we'll need time limits or some garbage, but initially we can skip that.

## Use Cases
* Profiles
  * [Register](UseCase_Register)
  * [Login](UseCase_Login)
  * [Logout](UseCase_Logout)
* Game Management
  * [Create](UseCase_Create)
  * [Join](UseCase_Join)
  * [List](UseCase_List_Games)
* Game Play - Orders
  * [Communicate](UseCase_Communicate)
  * [View Board](UseCase_View_Board)
  * [View Order History](UseCase_View_Order_History)
  * Regular Phase
    * [Move](UseCase_Move)
    * [Support](UseCase_Support)
    * [Convoy](UseCase_Convoy)
    * [_Hold_](UseCase_Move)
  * Retreat Phase
    * [Retreat](UseCase_Retreat)
    * [Disband](UseCase_Disband)
  * Supply Phase
    * [Deploy](UseCase_Deploy)
    * [Disband](UseCase_Disband)
    * [Continue](UseCase_Continue)