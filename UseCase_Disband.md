# Disband

If a country has more [units](Terms#Unit) than [resource bases](Terms#Resource_Base) after the Winter phases are complet, it must issue disband orders to [units](Terms#Unit) until it has as many as there are [resource bases](Terms#Resource_Base). A country may issue a disband order for any of their dislodged [units](Terms#Unit), and is required to do so if there is no empty valid adjacent [province](Terms#Province).

## Path
/Game/(\d+)/Disband/(\d+)

## Method
POST

## in-url-params
 * the id of the game
 * the id of the `source province`

## returns
 * [Success](JSON_Success) or [Failure](JSON_Failure)
