# Support Unit

Indicate that a unit in the source province will support another unit, as indicated by a provided source and target. To support a unit that is not moving, specify the source and target as being the same. The unit in the supporting province must belong to the country of the current player.

## Path
/Game/(\d+)/Support/(\d+)/(\d+)/(\d+)

## Method
POST

## in-url-params
 * the id of the game
 * the id of the supporting province
 * the id of the supported province source
 * the id of the supported province target

## returns
 * [Success](JSON_Success) or [Failure](JSON_Failure)