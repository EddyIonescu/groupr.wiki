# API Descriptions

## Users
```JSON
users { 
    id: Long {
        name: String,
        bio: String,
        pic: URL,
    }
}
```

## Groups
```JSON
groups {
    id: Long {
        active: Bool,
        name: String,
        creatorid: Long,
        numrequested: Short,
        nummatched: Short,
        description: String,
    }
}
```