# Deploy

If a [country](Terms#Country) has fewer [units](Terms#Unit) than [resource bases](Terms#Resource_Base) during the [supply phase](Terms#Supply_Phase), they may deploy up to that many [units](Terms#Unit) to valid unoccupied [provinces](Terms#Province) that contain [resource bases](Terms#Resource_Base).

## Path
/Game/(\d+)/Deploy/(\d+)/(army|fleet)

## Method
POST

## in-url-params
 * the id of the game
 * the province to deploy to
 * the type of unit to deploy

## returns
 * [Success](JSON_Success) or [Failure](JSON_Failure)
 
 