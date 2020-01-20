# Convoy

Allow a convoy across a `fleet`. The `convoying province` must contain a `fleet` belonging to the `current player`'s `country` and must not be a `coastal province`. The `convoyed source` must be a `coastal province` that contains an `army`. The `convoyed target` must be a `coastal province`.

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