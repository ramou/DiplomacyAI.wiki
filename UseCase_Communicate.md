# Communicate

When a country wishes to communicate with one or more other countries in a game.

## Path
/Game/(\d+)/Communicate/((?:\d+)(?:,\d+)*)

## Method
POST

## in-url-params
 * the id of the game
 * a comma-separated list of country ids to receive the communication

## params
 * message - the message to be sent to those countries.

## returns
 * [Message](JSON_Message) or [Failure](JSON_Failure)