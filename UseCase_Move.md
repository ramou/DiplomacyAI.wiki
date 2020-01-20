# Move or Attack (or Hold)

Move or attack a unit. Moving a unit to its own position is a hold. The unit in the source province must belong to the current player.

## Path
/Game/(\d+)/Move/(\d+)/(\d+)

## Method
POST

## in-url-params
 * the id of the game
 * the source province
 * the target province

## returns
 * [Success](JSON_Success) or [Failure](JSON_Failure)