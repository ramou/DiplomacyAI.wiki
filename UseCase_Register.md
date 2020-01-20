# Register

To register with the service. Must be registered and logged in to create/join/leave a game or make moves in a given game.

## Path
/Game/Register

## Method
POST

## params
 * username - the username of the user registering
 * password - the password of the user registering
 * email - the email of the user registering

## returns
 * [User](JSON_User) or [Failure](JSON_Failure)