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
dateTermsOfServiceAccepted | string | Date on which the user accepted the terms of service
groups | array | List of unique identifiers of the groups the user belongs to
meta | object | Metadata
meta.tags | array | tags/labels/keywords that can be used for searching and filtering

####Example User
```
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
    "dateTermsOfServiceAccepted":"2015-10-13T17:45:55.220Z",
    "groups": ["55ef3156703cc842c8b476b1", "55ef3156703cc842c8b476b2"],
    "meta": {
        "tags": ["tenant1"]
    }
}
```

##List Users `GET`
This endpoint returns all users for your institution

```
# route / example
GET https://api.acatar.com/users/
```

####Example Request
```
curl "https://api.acatar.com/users/" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```
// using fetch
fetch('https://api.acatar.com/users/', {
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
    url: 'https://api.acatar.com/users/',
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
            "dateTermsOfServiceAccepted":"2015-10-13T17:45:55.220Z",
            "groups": ["55ef3156703cc842c8b476b1", "55ef3156703cc842c8b476b2"],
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
            "dateTermsOfServiceAccepted":"2015-10-13T17:45:55.220Z",
            "groups": ["55ef3156703cc842c8b376b1", "55ef2156703cc842c8b476b2"],
            "meta": {
                "tags": ["tenant1"]
            }
        }
    ]
}
```

##Get User `GET`
This endpoint retrieves a single User

```
# route
GET https://api.acatar.com/users/:uid

# example
GET https://api.acatar.com/users/55ef3156703cc842c8b476b4
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the user you wish to retrieve

####Example Request
```
curl "https://api.acatar.com/users/55ef3156703cc842c8b476b4" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```
// using fetch
fetch('https://api.acatar.com/users/55ef3156703cc842c8b476b4', {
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
    url: 'https://api.acatar.com/users/55ef3156703cc842c8b476b4',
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
        "dateTermsOfServiceAccepted":"2015-10-13T17:45:55.220Z",
        "groups": ["55ef3156703cc842c8b476b1", "55ef3156703cc842c8b476b2"],
        "meta": {
            "tags": ["tenant1"]
        }
    }
}
```

## Find User By Email `GET`
This endpoint will try to find a user by email. If the user exists, the payload will contain the user object. If the user does not exist, the payload will be `null`

```
# route
GET https://api.acatar.com/users/by/email/:email

# example
GET https://api.acatar.com/users/by/email/jane.doe@institution.com
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
email  | string  | The email id of the user you are trying to find

####Example Request
```
curl "https://api.acatar.com/users/users/by/email/jane.doe@institution.com" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```
// using fetch
fetch('https://api.acatar.com/users/by/email/jane.doe@institution.com', {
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
    url: 'https://api.acatar.com/users/by/email/jane.doe@institution.com',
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
```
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
        "dateTermsOfServiceAccepted":"2015-10-13T17:45:55.220Z",
        "groups": ["55ef3156703cc842c8b476b1", "55ef3156703cc842c8b476b2"],
        "meta": {
            "tags": ["tenant1"]
        }
    }
}
```

####Example Response `200` (User Not Found)
```
{
    "status": 200,
    "payload": null
}
```

##Create User `POST`
This endpoint creates a User. Note: Only the `email`, `firstName` and `lastName` fields are required. `tenantUid` will be auto-poulated. Adding a local membership to a user is a [separate api call](https://github.com/Acatar/acatar-apis/wiki/User-Membership).

```
# route / example
POST https://api.acatar.com/users/
```

```
curl "https://api.acatar.com/users/" /
    -X POST /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"email":"jane.doe@institution.com","firstName":"Jane","lastName":"Doe"}'
```

```
// using fetch
fetch('https://api.acatar.com/users/', {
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

```
// using jQuery
$.ajax({
    type: 'POST',
    url: 'https://api.acatar.com/users/',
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
```
{
    "status": 201,
    "payload": {
        "insertedUid":"561d4ca149ecd093355a1b9a",
    }
}
```

##Edit User `PATCH`

This endpoint lets you update certain fields on the user object. Note: For now, only the `firstName` and `lastName` fields can be modified through this api.

```
# route
PATCH https://api.acatar.com/users/:uid

# example
PATCH https://api.acatar.com/users/561d4ca149ecd093355a1b9a
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the user you wish to edit

####Example Request
```
curl "https://api.acatar.com/users/561d4ca149ecd093355a1b9a" /
    -X PATCH /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"firstName":"Jane", "lastName":"Doe"}'
```

```
// using fetch
fetch('https://api.acatar.com/users/561d4ca149ecd093355a1b9a', {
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

```
// using jQuery
$.ajax({
    type: 'PATCH',
    url: 'https://api.acatar.com/users/561d4ca149ecd093355a1b9a',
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
```
{
    "status": 200,
    "payload": {
        "matchedCount":1,
        "modifiedCount":1
    }
}
```

> Note: `matchedCount` refers to the number of records found and `modifiedCount` refers to the number of records updated