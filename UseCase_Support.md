# Support Unit

This indicates that a [unit](Terms#Unit) in the `supporting province` will support a [unit](Terms#Unit) in the `supported source` acting on the `supported target`. To support a [unit](Terms#Unit) that is not moving, specify the `supported source` and `supported target` as being the same. The [unit](Terms#Unit) in the `supporting province` must belong to the country of the current player and must be able to move into the `supported target` i.e. a [fleet](Terms#Fleet) can only specify a `supported target` that is a [water province](Terms#Water_Province).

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