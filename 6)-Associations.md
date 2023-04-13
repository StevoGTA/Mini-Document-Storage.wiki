### Overview

Associations provide an easy way to associate Documents with one another.  Associations use a "from/to" approach and provide "many to many" relationships.  The "from" and "to" Documents can be the same type, but do not need to be an often are not.  Associations can be used to provide "Parent/Child" relationships between Documents.  They are also the recommended approach to modeling application collections that are created and maintained by users.

Associations are very easy to create, and must be maintained by the application.

### Properties

|Property|Description|
|:--|:--|
|name|Client-defined string|
|fromType|Type of the "from" Document|
|toType|Type of the "to" Document|

`name`: The name of this Association.<br><br>
`fromType`: Type of the "from" Document.<br><br>
`toType`: Type of the "to" Document.<br><br>

### Usage

An Association must be registered before it can be used.  Registering an Association simply involves providing the above properties.

After registration, the application can update the Association as needed by sending the necessary "add" and "remove" actions.

Then the application can query the Association in various ways:
- Query _all_ associations.
- Retrieve all "to" Documents "from" a specific Document.
- Retrieve all "from" Documents "to" a specific Document.
