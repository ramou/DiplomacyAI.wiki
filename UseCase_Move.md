# Move or Attack (or Hold)

Move a [unit](Terms#Unit). When the `source province` and `target province` are the same the move is a hold. When there is a [foreign unit](Terms#Foreign_Unit) moving into the `target province` then the move becomes an attack. When there is a [foreign unit](Terms#Foreign_Unit) already in the `target province` that is not moving, or moving to the 'source province', then the move also becomes an attack. Exceptionally, if a [unit](Terms#Unit) in the `target province` is moving into the `source province` and the [unit](Terms#Unit) in the `source province` moves by convoy, or vice-versa, then this does not prompt an attack.

The [unit](Terms#Unit) in the `source province` must belong to the current player. If the `source province` contains a [fleet](Terms#Fleet), the `target province` must be a [water province](Terms#Water_Province). If the `source province` contains an [army](Terms#Army), the `target province` must be a [land province](Terms#Land_Province). If the `source province` is a [coastal province](Terms#Coastal_Province) containing an [army](Terms#Army) any other [coastal province](Terms#Coastal_Province) is a valid `target province` if there is any path of [fleets](Terms#Fleet) between the `source province` and the `target province` that could validly issue convoy commands. Aside from the potential for an [army](Terms#Army) to convoy, if the `source province` and `target province` differ, then [units](Terms#Unit) may only move to adjacent [provinces](Terms#Province) (or hold).

## Path
/Game/(\d+)/Move/(\d+)/(\d+)

## Method
POST

## in-url-params
 * the id of the game
 * the `source province`
 * the `target province`

## returns
 * [Success](JSON_Success) or [Failure](JSON_Failure)