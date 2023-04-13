### Overview

Collections provide an easy way to automatically group Documents together.  Collections are maintained by the system as Documents are created, updated, and marked as not active.  At any time, the Client can query the count of Documents in the Collection or the Collection contents.

### Properties

|Property|Description|
|:--|:--|
|name|Client-defined string|
|type|Document type|
|relevantProperties|Array of property values relevant to this Collection|
|isIncludedSelector*|Name of function that determines inclusion|
|isIncludedSelectorInfo*|Additional info needed by the inclusion function|
|isIncludedFunction*|Platform native function that determines inclusion|

`name`: The name of this Collection.<br><br>
`type`: The Document type for this Collection.<br><br>
`relevantProperties`: The specific properties of the Document `payload` that are relevant for this Collection.  The Collection inclusion will only be checked when a Document is updated if the updated properties overlap with this array.<br><br>
`isIncludedSelector`: The function name that determines inclusion.  Certain functions are "built-in" as part of the system.  Otherwise the actual function must be registered before it is needed.<br><br>
`isIncludedSelectorInfo`: A key/value dictionary that can provide additional info to the inclusion function.<br><br>
`isIncludedFunction`: For native deployments, instead of providing the function name and info, the application can provide the function itself.<br><br>

### Usage

A Collection must be registered before it can be used.  Registering a Collection involves providing the above properties as needed based on the application and deployment needs.  Subsequently the Client can query the count of Documents in the Collection (as in cases where the application is displaying a number in the UI) and can query the contents of the Collection.
