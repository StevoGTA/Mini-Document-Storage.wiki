### General
```
Return status codes
    200: Success
    400: Invalid request
        Return body is JSON {error: error} (See specific API endpoints for specific errors)
    401: Unauthorized
        Return body is JSON {error: "Invalid authorization"}
    409: Conflict
        The Cache/Collection/Index is not up-to-date.  Repeat the same call until receiving a 200 response.
    500: Server internal error
        Return body is JSON {error: "Internal error"}
```

### Association

```
Association Register V1
    PUT /v1/association/:documentStorageID
        => documentStorageID (path)
        => json (body)
            {
                "name" :String,
                "fromDocumentType" :String,
                "toDocumentType" :String,
            }
```

```
Association Update V1
    PUT /v1/association/:documentStorageID/:name
        => documentStorageID (path)
        => name (path)
        => json (body)
            [
                {
                    "action" :"add" or "remove",
                    "fromID" :String,
                    "toID :String,
                }
            ]
```

```
Association Get V1
    GET /v1/association/:documentStorageID/:name
        => documentStorageID (path)
        => name (path)
        => fromID -or- toID (query, optional)
        => startIndex (query, optional, default is 0)
        => count (query, optional, default is all)
        => fullInfo (query, optional, default is 0)
    
        <= Content-Range Header
        <= json (no fromID nor toID given)
            [
                {
                    "fromDocumentID" :String,
                    "fromDocumentRevision" :Int,
                    "toDocumentID" :String,
                    "toDocumentRevision" :Int,
                },
                ...
            ]
        <= json (fromID or toID given, fullInfo == 0)
            [
                {
                    "documentID" :String,
                    "revision" :Int,
                },
                ...
            ]
        <= json (fromID or toID given, fullInfo == 1)
            [
                {
                    "documentID" :String,
                    "revision" :Int,
                    "active" :0/1,
                    "creationDate" :String,
                    "modificationDate" :String,
                    "json" :
                        {
                            "key" :Any,
                            ...
                        },
                    "attachments" :
                        {
                            id :
                                {
                                    "revision" :Int,
                                    "info" :
                                        {
                                            "key" :Any,
                                            ...
                                        },
                                },
                                ...
                        },
                },
                ...
            ]
```

```
Association Get Value V1
    GET /v1/association/:documentStorageID/:name/:action
        => documentStorageID (path)
        => name (path)
        => action (path, "detail" or "sum")
        => fromID (query, can specify multiple)
        => cacheName (query)
        => cachedValueName (query, can specify multiple)
    
        <= HTTP Status 409 if cache is out of date => call endpoint again
        <= json (for action "detail")
            [
                {
                    fromID :String,
                    toID :String,
                    cachedValueName1 :Int or String,
                    ...
                },
            ]
        <= json (for action "sum")
            {
                count :Int (total relevant documents)
                cachedValueName1 :Int,
                ...
            }
```

### Cache

```
Cache Register V1
    PUT /v1/cache/:documentStorageID
        => documentStorageID (path)
        => json (body)
            {
                "name" :String,
                "documentType" :String,
                "relevantProperties" :[String],
                "valueInfos" :
                    [
                        {
                            "name" :String,
                            "valueType" :"integer" or "string",
                            "selector" :String,
                        },
                        ...
                    ]
            }
```

```
Cache Status V1
    HEAD /v1/cache/:documentStorageID/:name
        => documentStorageID (path)
        => name (path)
    
        <= HTTP Status 409 if cache is out of date or 200 if up-to-date
```

```
Cache Get Value V1
    GET /v1/cache/:documentStorageID/:name
        => documentStorageID (path)
        => name (path)
        => valueName (query, can specify multiple, must specify at least one)
        => id (query, optional, can specify multiple)
    
        <= HTTP Status 409 if cache is out of date => call endpoint again
        <= json
            [
                {
                    documentID :String,
                    cachedValueName1 :Int or String,
                    ...
                },
                ...
            ]
```

### Collection

```
Collection Register V1
    PUT /v1/collection/:documentStorageID
        => documentStorageID (path)
        => json (body)
            {
                "name" :String,
                "documentType" :String,
                "relevantProperties" :[String],
                "isUpToDate" :Int (0 or 1)
                "isIncludedSelector" :String,
                "isIncludedSelectorInfo" :
                    {
                        "key" :Any,
                        ...
                    },
            }
```

```
Collection Get Document Count V1
    HEAD /v1/collection/:documentStorageID/:name
        => documentStorageID (path)
        => name (path)
    
        <= HTTP Status 409 if collection is out of date => call endpoint again
        <= Content-Range Header
```

```
Collection Get V1
    GET /v1/collection/:documentStorageID/:name
        => documentStorageID (path)
        => name (path)
        => startIndex (query, optional, default is 0)
        => count (query, optional, default is all)
        => fullInfo (query, optional, default is 0)
    
        <= HTTP Status 409 if collection is out of date => call endpoint again
        <= Content-Range Header
        <= json (fullInfo == 0)
            [
                {
                    "documentID" :String,
                    "revision" :Int,
                },
                ...
            ]
        <= json (fullInfo == 1)
            [
                {
                    "documentID" :String,
                    "revision" :Int,
                    "active" :0/1,
                    "creationDate" :String,
                    "modificationDate" :String,
                    "json" :
                        {
                            "key" :Any,
                             ...
                        },
                    "attachments":
                        {
                            id :
                                {
                                    "revision" :Int,
                                    "info" :
                                        {
                                            "key" :Any,
                                            ...
                                        },
                                },
                                ...
                        },
                },
                ...
            ]
```

### Document

```
Document Create V1
    POST /v1/document/:documentStorageID/:type
        => documentStorageID (path)
        => documentType (path)
        => json (body)
            [
                {
                    "documentID" :String (optional),
                    "creationDate" :String (optional),
                    "modificationDate" :String (optional),
                    "json" :
                        {
                             "key" :Any,
                            ...
                        },
                },
                ...
            ]
    
        <= json
            [
                {
                    "documentID" :String,
                    "creationDate" :String,
                    "modificationDate" :String,
                    "revision" :Int,
                },
                ...
            ]
```

```
Document Get Count V1
    HEAD /v1/document/:documentStorageID/:type
        => documentStorageID (path)
        => documentType (path)
    
        <= Content-Range Header
```

```
Document Get V1
    GET /v1/document/:documentStorageID/:type
        => documentStorageID (path)
        => documentType (path)
    
        => sinceRevision (query)
        => count (query, optional, default is all)
            -or-
        => id (query, can specify multiple)
    
        => fullInfo (query, optional, default is 0)
    
        <= Content-Range Header
        <= json (fullInfo == 0)
            [
                {
                    "documentID" :String,
                    "revision" :Int,
                },
                ...
            ]
        <= json (fullInfo == 1)
            [
                {
                    "documentID" :String,
                    "revision" :Int,
                    "active" :0/1,
                    "creationDate" :String,
                    "modificationDate" :String,
                    "json" :
                        {
                            "key" :Any,
                            ...
                        },
                    "attachments":
                        {
                            id :
                                {
                                    "revision" :Int,
                                    "info" :
                                        {
                                            "key" :Any,
                                            ...
                                        },
                                },
                                ...
                        }
                },
                ...
            ]
```

```
Document Update V1
    PATCH /v1/document/:documentStorageID/:type
        => documentStorageID (path)
        => documentType (path)
        => json (body)
            [
                {
                    "documentID" :String,
                    "updated" : (optional)
                        {
                            "key" :Any,
                            ...
                        },
                    "removed" : (optional)
                        [
                            "key",
                            ...
                        ],
                    "active" :0/1 (optional),
                },
                ...
            ]
    
        <= json
            [
                {
                    "documentID" :String,
                    "revision" :Int,
                    "active" :0/1,
                    "modificationDate" :String,
                    "json" :
                        {
                            "key" :Any,
                            ...
                        },
                },
                ...
            ]
```

```
Document Attachment Add V1
    POST /v1/document/:documentStorageID/:type/:documentID/attachment
        => documentStorageID (path)
        => type (path)
        => documentID (path)
        => json (body)
            {
                "info" :
                    {
                        "key" :Any,
                        ...
                    },
                "content" :String (Base64 encoded)
            }
    
        <= json
            {
                "id" :String,
                "revision" :Int
            }
```

```
Document Attachment Get V1
    GET /v1/document/:documentStorageID/:type/:documentID/attachment/:attachmentID
        => documentStorageID (path)
        => type (path)
        => documentID (path)
        => attachmentID (path)
    
        <= data
```

```
Document Attachment Update V1
    PATCH /v1/document/:documentStorageID/:type/:documentID/attachment/:attachmentID
        => documentStorageID (path)
        => type (path)
        => documentID (path)
        => attachmentID (path)
        => json (body)
            {
                "info" :
                    {
                        "key" :Any,
                        ...
                    },
                "content" :String (Base64 encoded),
            }
    
        <= json
            {
                "revision" :Int,
            }
```

```
Document Attachment Remove V1
    DELETE /v1/document/:documentStorageID/:type/:documentID/attachment/:attachmentID
        => documentStorageID (path)
        => type (path)
        => documentID (path)
        => attachmentID (path)
```

### Index

```
Index Register V1
    PUT /v1/index/:documentStorageID
        => documentStorageID (path)
        => json (body)
            {
                "name" :String,
                "documentType" :String,
                "relevantProperties" :[String],
                "keysSelector" :String,
                "keysSelectorInfo" :
                    {
                        "key" :Any,
                        ...
                    },
            }
```

```
Index Status V1
    HEAD /v1/index/:documentStorageID/:name
        => documentStorageID (path)
        => name (path)
    
        <= HTTP Status 409 if cache is out of date or 200 if up-to-date
```

```
Index Get V1
    GET /v1/index/:documentStorageID/:name
        => documentStorageID (path)
        => name (path)
        => key (query, can specify multiple)
        => fullInfo (query, optional, default is 0)
    
        <= HTTP Status 409 if collection is out of date => call endpoint again
        <= json (fullInfo == 0)
            {
                "key": {String (documentID) : Int (revision)},
                ...
            }
        <= json (fullInfo == 1)
            {
                "key":
                    {
                        "documentID" :String,
                        "revision" :Int,
                        "active" :0/1,
                        "creationDate" :String,
                        "modificationDate" :String,
                        "json" :
                            {
                                "key" :Any,
                                ...
                            },
                        "attachments":
                            {
                                id :
                                    {
                                        "revision" :Int,
                                        "info" :
                                            {
                                                "key" :Any,
                                                ...
                                            },
                                    },
                                    ...
                            },
                    },
                ...
            }
```

### Info

```
Info Get V1
    GET /v1/info/:documentStorageID
        => documentStorageID (path)
        => key (query, can specify multiple)
    
        <= json
            {
                key (String) :String,
                ...
            }
```

```
Info Set V1
    POST /v1/info/:documentStorageID
        => documentStorageID (path)
        => json (body)
            {
                key (String) :String,
                ...
            }
```

### Internal

```
Internal Set V1
    POST /v1/internal/:documentStorageID
        => documentStorageID (path)
        => json (body)
            {
                key (String) :String,
                ...
            }
```
