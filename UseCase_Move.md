# Move or Attack (or Hold)

Move or attack a unit. Moving a unit to its own position is a hold. The unit in the source province must belong to the current player. If the source province contains an army, the target province must be land. If the source province contains a fleet, the target province must be water.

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