### Overview

Caches provide a performant way to retrieve specific properties about Documents or large numbers of Documents, and often a performant way to retrieve aggregate data on a large number of Documents, especially when accessed via an Association.  Caches are maintained by the system as Documents are created and updated.  At any time, the Client can query the Cache contents.

Caches work by calling a function any time a relevant Document is created or updated.  This function simply retrieves a property value from the Document.  In certain deployments, there are "built-in" functions that can be referenced while in other deployments, the function must always be provided.

### Properties
		static	let	nameTableColumn = SQLiteTableColumn("name", .text, [.notNull, .unique])
		static	let	typeTableColumn = SQLiteTableColumn("type", .text, [.notNull])
		static	let	relevantPropertiesTableColumn = SQLiteTableColumn("relevantProperties", .text, [.notNull])
		static	let	infoTableColumn = SQLiteTableColumn("info", .blob, [.notNull])

|Property|Description|
|:--|:--|
|name|Client-defined string|
|type|Document type|
|relevantProperties|Array of property values relevant to this Collection|
|info|Array of objects specifying the property name, property value type, and function name|

`name`: The name of this Cache.<br><br>
`type`: The Document type for this Cache.<br><br>
`relevantProperties`: The specific properties of the Document `payload` that are relevant for this Cache.  The Cache will only be updated when a Document is updated if the updated properties overlap with this array.<br><br>
`info`: A Cache can cache any number of properties.  This array gives info for each of the properties in-play.  For each property, the Cache needs the property name, the property value type (used in some cases to configure the persistent storage), and the name of the function to retrieve the value from the Document.  Certain functions are "built-in" as part of the system.  Otherwise the actual function must be registered before it is needed.  For native deployments, instead of providing the function name, the application can provide the function itself.<br><br>

### Basic Usage

A Cache must be registered before it can be used.  Registering a Cache involves providing the above properties as needed based on the application and deployment needs.

### Advanced Usage by Leveraging Associations

A Cache by itself can be helpful, but it really shines when accessed through an Association.  For example, querying the length of a Playlist Document associated with various Song Documents can be achieved with minimal work by creating an Association from the Playlist Document to the Song Document, creating a Cache on the Song Document to cache the length property, and querying the Association to retrieve the sum of the length values, which is achieved with simple math operations and without introspecting any of the Song Documents.
