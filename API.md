# API Descriptions

## Users
```
users { 
    id: Long {
        uid: Long,
        name: String,
        bio: String,
        pic: URL
    }
}
```

## Groups
```
groups {
    id: Long {
        active: Bool,
        name: String,
        creatorid: Long,
        numhas: Short,
        numrequested: Short,
        nummatched: Short,
        description: String,
        reactions: {
            id: Long {
                userID: Long,
                liked: Boolean
            }
        }
    }
}
```