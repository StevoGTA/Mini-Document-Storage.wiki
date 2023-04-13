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
- Swift Ephemeral (full support)
- Swift SQLite (full support)
- C++ Ephemeral (limited support)
- C++ SQLite (limited support)
- Kotlin Ephemeral (limited support)
- Kotlin SQLite (limited support)

For client/server applications, the following deployment scenarios are available:
- JS Server (full support)
- Swift Ephemeral Server (full support)
- Swift SQLite Server (full support)

- JS Client (full support)
- Swift Client (full support)




- George Washington
* John Adams
+ Thomas Jefferson
