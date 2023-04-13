### Overview

Indexes provide an easy way to access Documents based on specific properties.  Indexes are maintained by the system as Documents are created and updated.  At any time, the Client can query the Index to access Documents.  

Indexes work by calling a function any time a relevant Document is created or updated.  This function inspects the Document and returns any number of strings, which must be unique in the scope of this Index.  Subsequently, the Client may provide one or more strings and the system will return the corresponding Documents.  In certain deployments, there are "built-in" functions that can be referenced while in other deployments, the function must always be provided.

### Properties

|Property|Description|
|:--|:--|
|name|Client-defined string|
|type|Document type|
|relevantProperties|Array of property values relevant to this Collection|
|keysSelector*|Name of function that generates keys|
|keysSelectorInfo*|Additional info needed by the keys function|
|keysFunction*|Platform native function that generates keys|

`name`: The name of this Collection.<br><br>
`type`: The Document type for this Collection.<br><br>
`relevantProperties`: The specific properties of the Document `payload` that are relevant for this Collection.  The Collection inclusion will only be checked when a Document is updated if the updated properties overlap with this array.<br><br>
`keysSelector`: The function name that generates keys.  Certain functions are "built-in" as part of the system.  Otherwise the actual function must be registered before it is needed.<br><br>
`keysSelectorInfo`: A key/value dictionary that can provide additional info to the keys function.<br><br>
`keysFunction`: For native deployments, instead of providing the function name and info, the application can provide the function itself.<br><br>

### Usage

An Index must be registered before it can be used.  Registering an Index involves providing the above properties as needed based on the application and deployment needs.  Subsequently the Client can query the Index to retrieve the Documents.
