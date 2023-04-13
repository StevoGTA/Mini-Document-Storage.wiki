### Architecture
Fundamentally, Mini Document Storage is built on Documents.  Documents have a type, payload, and optional Attachments among other inherent properties.  Interacting with the system is largely about creating, retrieving, and updating Documents and their Attachments.

Documents can be automatically grouped together in Collections.  A Document can be in any number of Collections or no Collections at all.  For example, Song Documents may be arranged by having Collections based on Artist or Genre.

Documents can be easily accessed through Indexes.  A Document can have any number of Index keys as it desires.  For example, File Documents may be indexed by their path.

Documents can be related to each other through Associations.  An Association is a many-to-many arrangement between Documents and the Documents can be of the same type or different types.  For example, Photo Documents may be arranged into Albums based on people or location.

In addition, it's possible to create a Cache for quick access to specific properties of Documents.  For example, creating a Cache of the length of Song Documents would allow a Playlist Association to quickly determine the total runtime of the Playlist.

Finally, for simple storage needs, there is a read/write global key/value store called Info and a write-only key/value store called Internal.

### Deployments

Mini Document Storage can be deployed in many scenarios and additional scenario support is being added regularly.

For native applications, the following deployment scenarios are available:
|Deployment      |Support|Details|
|:---------------|:-:|:-|
|Swift Ephemeral |Full|Swift deployment providing full API implementation backed by in-memory storage that is not persisted between launches|
|Swift SQLite    |Full|Swift deployment providing full API implementation backed by SQLite storage|
|C++ Ephemeral   |Limited|C++ deployment providing limited API implementation backed by in-memory storage that is not persisted between launches|
|C++ SQLite      |Limited|C++ deployment providing limited API implementation backed by SQLite storage|
|Kotlin Ephemeral|Limited|Kotlin deployment providing limited API implementation backed by in-memory storage that is not persisted between launches|
|Kotlin SQLite   |Limited|Kotlin deployment providing limited API implementation backed by SQLite storage|

For client/server applications, the following deployment scenarios are available:
|Deployment|Support|Details|
|:-|:-:|:-|
|JS Server/MySQL|Full|npm package providing full API implementation backed by MySQL|
|Swift Ephemeral Server|Full|Swift deployment providing full API implementation backed by in-memory storage that is not persisted between launches|
|Swift SQLite Server|Full|Swift deployment providing full API implementation backed by SQLite storage|

|Deployment|Support|Details|
|:-|:-:|:-|
|JS Client|Full|npm package providing full API access|
|Swift Client|Full|Swift module providing full API access|
