Documents have the following inherent properties:

| Property | Description |
|:--|:--|
|type|Client-defined String|
|id|Base64-encoded UUID|
|creationDate|Date the Document was created|
|modificationDate|Date the Document was last modified|
|revision|Integer revision unique to the Document type.  What if this description gets super, super long and needs to wrap to another line.  What happens exactly?|
|active|Flag indicating this Document is active|
|payload|Key/value dictionary or map|
|attachments|Array of Attachment info|

