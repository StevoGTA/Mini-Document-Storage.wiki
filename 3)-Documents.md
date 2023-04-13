### Overview
The Document is the core of the system.  

### Properties
Documents have the following inherent properties.  All other properties needed by the Client are stored in the `payload`.

|Property|Description|
|:--|:--|
|type|Client-defined String|
|id|Base64-encoded UUID|
|creationDate|Date the Document was created|
|modificationDate|Date the Document was last modified|
|revision|Integer revision unique to the Document type.  What if this description gets super, super long and needs to wrap to another line.  What happens exactly?|
|active|Flag indicating this Document is active|
|payload|Key/value dictionary or map|
|attachments|Array of Attachment info|



### Interactions

