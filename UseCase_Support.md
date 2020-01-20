# Support Unit

This indicates that a unit in the `supporting province` will support a unit in the `supported source` acting on the `supported target`. To support a unit that is not moving, specify the `supported source` and `supported target` as being the same. The unit in the `supporting province` must belong to the country of the current player.

## Path
/Game/(\d+)/Support/(\d+)/(\d+)/(\d+)

## Method
POST

## in-url-params
 * the id of the game
 * the id of the `supporting province`
 * the id of the `supported source`
 * the id of the `supported target`

## returns
 * [Success](JSON_Success) or [Failure](JSON_Failure)