# Retreat

If (and only if) a [unit](Terms#Unit) has been displaced, it must retreat to an adjacent, unoccupied `target province`. A [unit](Terms#Unit) that must retreat from the `source province` must choose a valid `target province` that is reachable from the `source province` as in a [Move](UseCase_Move), excluding the use of convoys. That is, an [army](Terms#Army) must retreat to a [land province](Terms#Land_Province) and a [fleet](Terms#Fleet) must retreat to a [water province](Terms#Water_Province). Retreating is optional, and a player may choose to [disband](UseCase_Disband) a [unit](Terms#Unit) instead of retreating. If there is no valid `target province` to retreat to, the unit needs to [disband](UseCase_Disband).

## Path
/Game/(\d+)/Retreat/(\d+)/(\d+)/

## Method
POST

## in-url-params
 * the id of the game
 * the `source province`
 * the `target province`

## returns
 * [Success](JSON_Success) or [Failure](JSON_Failure)
 
 