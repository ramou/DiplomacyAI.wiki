# Deploy

If a [country](Terms#Country) has fewer [units](Terms#Unit) than [resource bases](Terms#Resource_Base) during the [supply phase](Terms#Supply_Phase), they may deploy up to that many [units](Terms#Unit) to valid unoccupied 'source province'  that contain [resource bases](Terms#Resource_Base). If the [resource bases](Terms#Resource_Base) in the 'source province' is on a [coastal province](Terms#Coastal_Province), then the type 'fleet' or 'army' may be used to deploy that type of unit, otherwise, only 'army' may be specified.

## Path
/Game/(\d+)/Deploy/(\d+)/(army|fleet)

## Method
POST

## in-url-params
 * the id of the game
 * the is of the 'source province'
 * the type of unit to deploy

## returns
 * [Success](JSON_Success) or [Failure](JSON_Failure)
 
 