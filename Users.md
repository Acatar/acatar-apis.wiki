The `Users` endpoints are APIs related to operations on a user object:

* [List Users](https://github.com/Acatar/acatar-apis/wiki/Users#list-users-get)
* [Get User](https://github.com/Acatar/acatar-apis/wiki/Users#get-user-get)
* [Find User By Email](https://github.com/Acatar/acatar-apis/wiki/Users#find-user-by-email-get)
* [Create User](https://github.com/Acatar/acatar-apis/wiki/Users#create-user-post)
* [Edit User](https://github.com/Acatar/acatar-apis/wiki/Users#edit-user-patch)

A user object has the following schema:

Property | Type | Description
-------- | ----- | -----------
_id | string | A globally unique identifier for this user
email | string | The email of the user
firstName | string | The first name of the user
lastName | string | The last name of the user
tenantUid | string | The identifier for the tenant the user belongs to
aboutMe | string | User entered bio
links | array | User entered links
headline | string | User entered short information about the user
location | string | User entered location
avatarColor | string | Random color used on the user profile if a picture is absent
avatarUrl | string | A link to the users profile picture
meta | object | Metadata
meta.tags | array | tags/labels/keywords that can be used for searching and filtering

####Example User
```JSON
{
    "_id":"55ef3156703cc842c8b476b4",
    "email":"jane.doe@institution.com",
    "firstName":"Jane",
    "lastName":"Doe",
    "tenantUid":"55ef3156703cc842c8b476b3",
    "aboutMe":"Student at some institution",
    "links": [
        {"title": "Facebook", "link": "www.facebook.com/janedoe"},
    ],
    "headline":"Engineering student at institution",
    "location":"Pittsburgh, PA",
    "avatarColor":"blue",
    "avatarUrl":null,
    "meta": {
        "tags": ["tenant1"]
    }
}
```

##List Users `GET`
This endpoint returns all users for your institution

```HTTP
# route / example
GET https://api.uncompromising.education/users/
```

####Example Request
```Shell
curl "https://api.uncompromising.education/users/" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/users/', {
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

```JavaScript
// using jQuery
$.ajax({
    type: 'GET',
    url: 'https://api.uncompromising.education/users/',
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
```JSON
{
    "status": 200,
    "payload":[
        {
            "_id":"55ef3156703cc842c8b476b4",
            "email":"jane.doe@institution.com",
            "firstName":"Jane",
            "lastName":"Doe",
            "tenantUid":"55ef3156703cc842c8b476b3",
            "aboutMe":"Student1 at some institution",
            "links": [
                {"title": "Facebook", "link": "www.facebook.com/janedoe"},
            ],
            "headline":"Engineering student at institution",
            "location":"Pittsburgh, PA",
            "avatarColor":"blue",
            "avatarUrl":null,
            "meta": {
                "tags": ["tenant1"]
            }
        },
        {
            "_id":"55ef3156703cc842c8b476b5",
            "email":"john.doe@institution.com",
            "firstName":"John",
            "lastName":"Doe",
            "tenantUid":"55ef3156703cc842c8b476b3",
            "aboutMe":"Student1 at some institution",
            "links": [
                {"title": "Twitter", "link": "www.twitter.com/John"},
            ],
            "headline":"Arts student at institution",
            "location":"Pittsburgh, PA",
            "avatarColor":"red",
            "avatarUrl":null,
            "meta": {
                "tags": ["tenant1"]
            }
        }
    ]
}
```

##Get User `GET`
This endpoint retrieves a single User

```HTTP
# route
GET https://api.uncompromising.education/users/:uid

# example
GET https://api.uncompromising.education/users/55ef3156703cc842c8b476b4
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the user you wish to retrieve

####Example Request
```Shell
curl "https://api.uncompromising.education/users/55ef3156703cc842c8b476b4" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/users/55ef3156703cc842c8b476b4', {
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

```JavaScript
// using jQuery
$.ajax({
    type: 'GET',
    url: 'https://api.uncompromising.education/users/55ef3156703cc842c8b476b4',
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
```JSON
{
    "status": 200,
    "payload": {
        "_id":"55ef3156703cc842c8b476b4",
        "email":"jane.doe@institution.com",
        "firstName":"Jane",
        "lastName":"Doe",
        "tenantUid":"55ef3156703cc842c8b476b3",
        "aboutMe":"Student1 at some institution",
        "links": [
            {"title": "Facebook", "link": "www.facebook.com/janedoe"},
        ],
        "headline":"Engineering student at institution",
        "location":"Pittsburgh, PA",
        "avatarColor":"blue",
        "avatarUrl":null,
        "meta": {
            "tags": ["tenant1"]
        }
    }
}
```

## Find User By Email `GET`
This endpoint will try to find a user by email. If the user exists, the payload will contain the user object. If the user does not exist, the payload will be `null`

```HTTP
# route
GET https://api.uncompromising.education/users/by/email?email=:userEmail

# example
GET https://api.uncompromising.education/users/by/email?email=jane.doe%40institution.com
```

#####Query String Parameters
Name  | Type  | Description
---- | ---- | -------
email  | string  | The email id of the user you are trying to find

> Note: The query string parameter `email` needs to be url encoded.

####Example Request
```Shell
curl "https://api.uncompromising.education/users/users/by/email?email=jane.doe%40institution.com" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/users/by/email?email=jane.doe%40institution.com', {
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

```JavaScript
// using jQuery
$.ajax({
    type: 'GET',
    url: 'https://api.uncompromising.education/users/by/email?email=jane.doe%40institution.com',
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

####Example Response `200` (User Found)
```JSON
{
    "status": 200,
    "payload": {
        "_id":"55ef3156703cc842c8b476b4",
        "email":"jane.doe@institution.com",
        "firstName":"Jane",
        "lastName":"Doe",
        "tenantUid":"55ef3156703cc842c8b476b3",
        "aboutMe":"Student1 at some institution",
        "links": [
            {"title": "Facebook", "link": "www.facebook.com/janedoe"},
        ],
        "headline":"Engineering student at institution",
        "location":"Pittsburgh, PA",
        "avatarColor":"blue",
        "avatarUrl":null,
        "meta": {
            "tags": ["tenant1"]
        }
    }
}
```

####Example Response `200` (User Not Found)
```JSON
{
    "status": 200,
    "payload": null
}
```

##Create User `POST`
This endpoint creates a User. Note: Only the `email`, `firstName` and `lastName` fields are required. `tenantUid` will be auto-poulated. Adding a local membership to a user is a [separate api call](https://github.com/Acatar/acatar-apis/wiki/User-Membership).

```HTTP
# route / example
POST https://api.uncompromising.education/users/
```

```Shell
curl "https://api.uncompromising.education/users/" /
    -X POST /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"email":"jane.doe@institution.com","firstName":"Jane","lastName":"Doe"}'
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/users/', {
    method: 'POST',
    body: '{"email":"jane.doe@institution.com","firstName":"Jane","lastName":"Doe"}',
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

```JavaScript
// using jQuery
$.ajax({
    type: 'POST',
    url: 'https://api.uncompromising.education/users/',
    data: '{"email":"jane.doe@institution.com","firstName":"Jane","lastName":"Doe"}',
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
```JSON
{
    "status": 201,
    "payload": {
        "insertedUid":"561d4ca149ecd093355a1b9a",
    }
}
```

##Edit User `PATCH`

This endpoint lets you update certain fields on the user object. Note: For now, only the `firstName` and `lastName` fields can be modified through this api.

```HTTP
# route
PATCH https://api.uncompromising.education/users/:uid

# example
PATCH https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the user you wish to edit

####Example Request
```Shell
curl "https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a" /
    -X PATCH /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"firstName":"Jane", "lastName":"Doe"}'
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a', {
    method: 'PATCH',
    body: '{"firstName":"Jane", "lastName":"Doe"}',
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

```JavaScript
// using jQuery
$.ajax({
    type: 'PATCH',
    url: 'https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a',
    data: '{"firstName":"Jane", "lastName":"Doe"}',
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
```JSON
{
    "status": 200,
    "payload": {
        "matchedCount":1,
        "modifiedCount":1
    }
}
```

> Note: `matchedCount` refers to the number of records found and `modifiedCount` refers to the number of records updated
