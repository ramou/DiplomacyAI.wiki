# Convoy

Allow a [convoy](Terms#Convoy) across a [fleet](Terms#Fleet). The `convoying province` must contain a [fleet](Terms#Fleet) belonging to the current player's [country](Terms#Country) and must not be a [coastal province](Terms#Coastal_Province). The `convoyed source` must be a [coastal province](Terms#Coastal_Province) that contains an [army](Terms#Army). The `convoyed target` must be a [coastal province](Terms#Coastal_Province).

## Path
/Game/(\d+)/Convoy/(\d+)/(\d+)/(\d+)

## Method
POST

## in-url-params
 * the id of the game
 * The `convoying province`
 * The `convoyed source`
 * The `convoyed target`

## returns
 * [Success](JSON_Success) or [Failure](JSON_Failure)