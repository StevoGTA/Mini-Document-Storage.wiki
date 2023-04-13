### Overview

The Document is the core of the system.  

### Properties

Documents have the following inherent properties.  All other properties needed by the Client are stored in the `payload`.

|Property|Description|
|:--|:--|
|type|Client-defined string|
|id|Base64-encoded UUID|
|creationDate|Date the Document was created|
|modificationDate|Date the Document was last modified|
|revision|Integer revision unique to the Document type|
|active|Flag indicating this Document is active|
|payload|Key/value dictionary or map|
|attachments|Array of Attachment info|

### Details

`type`: The type is a string defined by the Client to separate this Document from Documents of other types.  The `type` is used by the rest of the system also as a way to separate things.<br><br>
`id`: The `id` is a UUID for guaranteed global uniqueness converted to a Base64 string for compactness.<br><br>
`creationDate`: The Date the Document was created.  The Date itself is implementation-specific to allow each deployment to integrate into its platform the best.  For example, the Swift deployments use the native Swift Date object, while the JS deployments use the RFC3339 "extended" string format.<br><br>
`modificationDate`: The Date the Document was created or last updated.  The system automatically updates this any time the Document `active`, `payload`, or `attachments` change.  The implementation are the same as for `creationDate`.<br><br>
`revision`: The `revision` is a monotonically increasing integer per Document type, maintained by the system.  Each Document of a particular `type` has a unique `revision`.<br><br>
`active`: Mini Document Storage does not have a "remove" or "delete" Document.  Since Documents may be referenced by other parts of the system, say through an Association or having the `id` directly stored, "removing" or "deleting" a Document is implemented by setting the `active` flag to false/0.  This also facilitates keeping any Document caching up to date easily.<br><br>
`payload`: The primary content as used by the application.  Fundamentally the `payload` is a key/value object which can contain any value type supported by the deployment.  The implementation of the `payload` is implementation-specific to allow each deployment to integrate into its platform the test.  For example, the Swift Ephemeral deployment will use a native Swift Dictionary, the Swift SQLite deployment will use a native Swift dictionary in-memory and JSON in the SQLite database, and the JS deployments use JSON across the board.<br><br>

### Attachments

Often an application will need to store additional data for a Document that is determined to be too sizable to store in the Document payload.  Mini Document Storage supports Document Attachments for such scenarios.  Attachments have the following properties.

|Property|Description|
|:--|:--|
|type|Client-defined string|
|id|Base64-encoded UUID|
|revision|Integer revision unique to the parent Document and Attachment id|
|info|Key/value dictionary or map|
|content|Data|

`type`: Each Attachment has a type which allows a Document to have Attachments of many types.<br><br>
`id`: Each Attachment has a unique `id` which allows it to be uniquely referenced.<br><br>
`revision`: The `revision` is a monotonically increasing integer for this `id`, maintained by the system.<br><br>
`info`: The `info` is a key/value object which allows the application to store any additional info about this Attachment separate from the `content`.  For example, the `content` may be actual JPEG binary data and the `info` can contain additional metadata as desired.<br><br>
`content`: This is an opaque collection of bytes.  It may be binary data, text data, JSON as a string, or any other form as desired by the application.  It is up to the application to provide and consume the bytes as needed.<br><br>

