### Overview

Certain applications have the need to store persistent info not associated with any particular Document that must be kept secure.  This info can be stored in Internals, which is a simple key/value storage.

Typically this is useful in client/server deployments where clients can only store values and these values are then subsequently used in the server only.  For example, the application may have a need to collect access info from a User where this info is used by the server to perform work on behalf of the User.

### Properties

|Property|Description|
|:--|:--|
|key|string|
|value|Value|

`key`: A string.<br><br>
`value`: Any value type supported by the deployment.<br><br>

### Usage

At any time, the application can store a key/value pair in Info.  Retrieval of the value is dependent on the deployment.  