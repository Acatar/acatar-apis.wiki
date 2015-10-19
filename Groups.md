The `Groups` endpoints are APIs related to groups in the application:

* [List Groups](https://github.com/Acatar/acatar-apis/wiki/Groups#list-group-get)
* [Get Group](https://github.com/Acatar/acatar-apis/wiki/Groups#get-group-get)
* [Create Group](https://github.com/Acatar/acatar-apis/wiki/Groups#create-group-post)
* [Edit Group](https://github.com/Acatar/acatar-apis/wiki/Groups#edit-group-patch)


Group Schema:

Property  | Type  | Description
-------|----|-------
_id  | string  | A globally unique identifier for this group
name  | string  | The name of the group
description  | string  | The description of the group
courseUid  | string  | The identifier for the course the group belongs to
tenantUid  | string  | The identifier for the tenant the group belongs to
users  | array  | List of unique identifiers of the users that are part of this group
meta  | object  | Metadata
meta.tags  | array  | tags/labels/keywords that can be used for searching and filtering

####Example Group
```
{
    "_id":"25ef3156703cc842c8b476b1",
    "name":"Student",
    "description":"Student group for Course1",
    "courseUid":"55ef3156703cc842c8b476c3",
    "tenantUid":"54ef3156703cc842c8b476c2",
    "users": ["55ef3156703cc842c8b476c3", "55ef3156703cc842c8b476c4"],
    "meta": {
        "tags": ["tenant1"]
    }
}
```

> Note: When a course is created, a set of course based groups are automatically created (e.g. STUDENT, FACULTY, etc..)

##List Groups `GET`
This endpoint retrieves all Groups.

```
# route
GET https://api.acatar.com/groups/

# example
GET https://api.acatar.com/groups/
```

####Example Request
```
curl "https://api.acatar.com/groups/" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```
// using fetch
fetch('https://api.acatar.com/groups/', {
    method: 'GET',
    headers: {
        'Accept': 'application/vnd.acatar.20150825+json',
        'Authorization': 'Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...',
    }
}).then(function(response) {
    return response.json();
}).then(function(json) {
    console.log('parsed json', json);
}).catch(function(ex) {
    console.log('fetch failed', ex);
});
```

```
// using jQuery
$.ajax({
    type: 'GET',
    url: 'https://api.acatar.com/groups/',
    dataType: 'json',
    crossDomain: true,
    headers: {
        "Accept": "application/vnd.acatar.20150825+json",
        "Authorization": "Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...",
    }
}).done(function (data, status, jqXhr) {
    console.log(data);
});
```

####Example Response `200`
```
{
    "status": 200,
    "payload":[
        {
            "_id":"25ef3156703cc842c8b476b1",
            "name":"Student",
            "description":"Student group for Course1",
            "courseUid":"55ef3156703cc842c8b476c3",
            "tenantUid":"54ef3156703cc842c8b476c2",
            "users": ["55ef3156703cc842c8b476c3", "55ef3156703cc842c8b476c4"],
            "meta": {
                "tags": ["tenant1"]
            }
        },
        {
            "_id":"25ef3156703cc842c8b476b2",
            "name":"Faculty",
            "description":"Faculty group for Course1",
            "courseUid":"55ef3156703cc842c8b476c3",
            "tenantUid":"54ef3156703cc842c8b476c2",
            "users": ["55ef3156703cc842c8b476c6", "55ef3156703cc842c8b476c7"],
            "meta": {
                "tags": ["tenant1"]
            }
        },
    ]
}
```

##Get Group `GET`
This endpoint retrieves a single Group

```
# route
GET https://api.acatar.com/groups/:uid

# example
GET https://api.acatar.com/groups/55ef3156703cc842c8b476b4
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the group you wish to retrieve

####Example Request
```
curl "https://api.acatar.com/groups/55ef3156703cc842c8b476b4" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```
// using fetch
fetch('https://api.acatar.com/groups/55ef3156703cc842c8b476b4', {
    method: 'GET',
    headers: {
        'Accept': 'application/vnd.acatar.20150825+json',
        'Authorization': 'Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...',
    }
}).then(function(response) {
    return response.json();
}).then(function(json) {
    console.log('parsed json', json);
}).catch(function(ex) {
    console.log('fetch failed', ex);
});
```

```
// using jQuery
$.ajax({
    type: 'GET',
    url: 'https://api.acatar.com/groups/55ef3156703cc842c8b476b4',
    dataType: 'json',
    crossDomain: true,
    headers: {
        "Accept": "application/vnd.acatar.20150825+json",
        "Authorization": "Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...",
    }
}).done(function (data, status, jqXhr) {
    console.log(data);
});
```

####Example Response `200`
```
{
    "status": 200,
    "payload": {
        "_id":"25ef3156703cc842c8b476b1",
        "name":"Student",
        "description":"Student group for Course1",
        "courseUid":"55ef3156703cc842c8b476c3",
        "tenantUid":"54ef3156703cc842c8b476c2",
        "users": ["55ef3156703cc842c8b476c3", "55ef3156703cc842c8b476c4"],
        "meta": {
            "tags": ["tenant1"]
        }
    }
}
```

##Create Group `POST`
This endpoint creates a Group. The body of your request should include a [Group](https://github.com/Acatar/acatar-apis/wiki/Groups#example-group). Note: `courseUid` and `meta` fields are optional. `tenantUid` will be auto-poulated. `users` array will be populated when a user is added to the group through the [User-Groups](https://github.com/Acatar/acatar-apis/wiki/User-Groups) api.

```
# route
POST https://api.acatar.com/groups/

# example
POST https://api.acatar.com/groups/
```

####Example Request
```
curl "https://api.acatar.com/groups/" /
    -X POST /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"name":"Student","description":"Student group for course1"}'
```

```
// using fetch
fetch('https://api.acatar.com/groups/', {
    method: 'POST',
    body: '{"name":"Student","description":"Student group for course1"}',
    headers: {
        'Accept': 'application/vnd.acatar.20150825+json',
        'Authorization': 'Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...',
        'Content-Type': 'application/json'
    }
}).then(function(response) {
    return response.json();
}).then(function(json) {
    console.log('parsed json', json);
}).catch(function(ex) {
    console.log('fetch failed', ex);
});
```

```
// using jQuery
$.ajax({
    type: 'POST',
    url: 'https://api.acatar.com/groups/',
    data: '{"name":"Student","description":"Student group for course1"}',
    dataType: 'json',
    crossDomain: true,
    headers: {
        "Accept": "application/vnd.acatar.20150825+json",
        "Authorization": "Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...",
        "Content-Type": "application/json"
    }
}).done(function (data, status, jqXhr) {
    console.log(data);
});
```

####Example Response `201`
```
{
    "status": 201,
    "payload": {
        "insertedUid":"561d4ca149ecd093355a1b9a",
    }
}
```

####Edit Group `PATCH`
This endpoint updates fields on an existing Group. Note: Only the `name`, `description` and `courseUid` fields can be modified through this api.

```
# route
PATCH https://api.acatar.com/groups/:uid

# example
PATCH https://api.acatar.com/groups/561d4ca149ecd093355a1b9a
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the group you wish to edit

####Example Request
```
curl "https://api.acatar.com/groups/561d4ca149ecd093355a1b9a" /
    -X PATCH /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"name":"Students", "description":"Students group for course2"}'
```

```
// using fetch
fetch('https://api.acatar.com/groups/561d4ca149ecd093355a1b9a', {
    method: 'PATCH',
    body: '{"name":"Students", "description":"Students group for course2"}',
    headers: {
        'Accept': 'application/vnd.acatar.20150825+json',
        'Authorization': 'Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...',
        'Content-Type': 'application/json'
    }
}).then(function(response) {
    return response.json();
}).then(function(json) {
    console.log('parsed json', json);
}).catch(function(ex) {
    console.log('fetch failed', ex);
});
```

```
// using jQuery
$.ajax({
    type: 'PATCH',
    url: 'https://api.acatar.com/groups/561d4ca149ecd093355a1b9a',
    data: '{"name":"Students", "description":"Students group for course2"}',
    dataType: 'json',
    crossDomain: true,
    headers: {
        "Accept": "application/vnd.acatar.20150825+json",
        "Authorization": "Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...",
        "Content-Type": "application/json"
    }
}).done(function (data, status, jqXhr) {
    console.log(data);
});
```

####Example Response `200`
```
{
    "status": 200,
    "payload": {
        "matchedCount":1,
        "modifiedCount":1
    }
}
```