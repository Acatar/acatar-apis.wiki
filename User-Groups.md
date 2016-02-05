The following set of endpoints correspond to adding/removing users to/from groups:

* [Get User Groups](https://github.com/Acatar/acatar-apis/wiki/User-Groups#get-user-groups-get)
* [Add User To Group(s)](https://github.com/Acatar/acatar-apis/wiki/User-Groups#add-user-to-groups-post)
* [Remove User From Group(s)](https://github.com/Acatar/acatar-apis/wiki/User-Groups#remove-user-from-group-delete)

[Creating a User](https://github.com/Acatar/acatar-apis/wiki/Users#create-user-post) and [Adding Local Membership](https://github.com/Acatar/acatar-apis/wiki/User-Membership#add-local-membership-post) is not sufficient to enroll a student in a course. A user also needs to be added to a specific course based student group for the user to have access to that course. You can use the following APIs to add or remove users to or from any group.

> If you're not sure what group to add a user to, check out the [Groups](https://github.com/Acatar/acatar-apis/wiki/Groups) endpoint to retrieve a list of groups.

##Get User Groups `GET`
This endpoint retrieves a list of groups for a user.

```HTTP
# route
GET https://api.uncompromising.education/users/:uid/groups/

# example
GET https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the user you wish to retrieve

####Example Request
```Shell
curl "https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups', {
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
    url: 'https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups',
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
        "groups": ["55ef3156703cc842c8b476b1", "55ef3156703cc842c8b476b2"]
    }
}
```

##Add User To Group(s) `POST`
This endpoint adds the user to group(s). I.e. It will add the group(s) into the users group array.

>Note: The endpoint accepts an array of groups to add. If you want to add only one group, ensure that the array contains just one group.

```HTTP
# route
POST https://api.uncompromising.education/users/:uid/groups/

# example
POST https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the user


####Example Request
```Shell
curl "https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups" /
    -X POST /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"groups": ["561d4ca149ecd093355a1b9c", "561d4ca149ecd093355a1b9d"]}'
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups', {
    method: 'POST',
    body: '{"groups": ["561d4ca149ecd093355a1b9c", "561d4ca149ecd093355a1b9d"]}',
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
    url: 'https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups',
    data: '{"groups": ["561d4ca149ecd093355a1b9c", "561d4ca149ecd093355a1b9d"]}',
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
        "matchedCount":2,
        "modifiedCount":2
    }
}
```

> Note: If you try to add the user to group(s) that the user already belongs to, you will get the following response where the `modifiedCount` is 0:

```JSON
{
    "status": 200,
    "payload": {
        "matchedCount":2,
        "modifiedCount":0
    }
}
```

##Remove User From Group `DELETE`
This endpoint removes the user from group(s). I.e. It will remove the group(s) into the users group array.

>Note: The endpoint accepts an array of group(s) to remove. If you want to remove the user from only one group, ensure that the array contains just one group.

```HTTP
# route
DELETE https://api.uncompromising.education/users/:uid/groups/

# example
DELETE https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the user


####Example Request
```Shell
curl "https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups" /
    -X DELETE /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"groups": ["561d4ca149ecd093355a1b9c", "561d4ca149ecd093355a1b9d"]}'
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups', {
    method: 'DELETE',
    body: '{"groups": ["561d4ca149ecd093355a1b9c", "561d4ca149ecd093355a1b9d"]}',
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
    type: 'DELETE',
    url: 'https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/groups',
    data: '{"groups": ["561d4ca149ecd093355a1b9c", "561d4ca149ecd093355a1b9d"]}',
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
        "matchedCount":2,
        "modifiedCount":2
    }
}
```

> Note: If you try to remove a user from group(s) that the user does not belong to, you will get the following response where the `modifiedCount` is 0:

```JSON
{
    "status": 200,
    "payload": {
        "matchedCount":2,
        "modifiedCount":0
    }
}
```
