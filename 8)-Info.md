### Overview

Typical applications have the need to store persistent info that is not associated with any particular Document.  Info is where this can be stored.  Info is a simple key/value storage.

### Properties

|Property|Description|
|:--|:--|
|key|string|
|value|Value|

`key`: A string.<br><br>
`value`: Any value type supported by the deployment.<br><br>

### Usage

At any time, the application can store a key/value pair in Info.  Subsequently the application may query the value by giving the key.  Values may be removed.
