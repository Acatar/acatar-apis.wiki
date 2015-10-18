The following set of endpoints correspond to adding/removing users to/from groups:

* [Add User To Group](https://github.com/Acatar/acatar-apis/wiki/User-Groups#add-user-to-group-patch)
* [Remove User From Group](https://github.com/Acatar/acatar-apis/wiki/User-Groups#remove-user-from-group-patch)

[Creating a User](https://github.com/Acatar/acatar-apis/wiki/Users#create-user-post) and [Adding Local Membership](https://github.com/Acatar/acatar-apis/wiki/User-Membership#add-local-membership-post) is not sufficient to enroll a student in a course. A user also needs to be added to a specific course based student group for the user to have access to that course. You can use the following APIs to add or remove users to or from any group.

> If you're not sure what group to add a user to, check out the [Groups](https://github.com/Acatar/acatar-apis/wiki/Groups) endpoint to retrieve a list of groups.

##Add User To Group `PATCH`
This endpoint adds the user to a group. I.e. It will add the group into the users group array.

```
# route
PATCH https://api.acatar.com/users/:uid/add/group/:groupUid

# example
PATCH https://api.acatar.com/users/561d4ca149ecd093355a1b9a/add/group/561d6d23b8e42d498532801b
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the user
groupUid  | string  | The uid of the group you wish to add the user to


####Example Request
```
curl "https://api.acatar.com/users/561d4ca149ecd093355a1b9a/add/group/561d6d23b8e42d498532801b" /
    -X PATCH /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
```

```
// using fetch
fetch('https://api.acatar.com/users/561d4ca149ecd093355a1b9a/add/group/561d6d23b8e42d498532801b', {
    method: 'PATCH',
    headers: {
        'Accept': 'application/vnd.acatar.20150825+json',
        'Authorization': 'Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...'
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
    url: 'https://api.acatar.com/users/561d4ca149ecd093355a1b9a/add/group/561d6d23b8e42d498532801b',
    data: '{"groupUid":"361d4ca149ecd493355a1b9a"}',
    dataType: 'json',
    crossDomain: true,
    headers: {
        "Accept": "application/vnd.acatar.20150825+json",
        "Authorization": "Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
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

> Note: If you try to add the user to a group that the user already belongs to, you will get the following response where the `modifiedCount` is 0:

```
{
    "status": 200,
    "payload": {
        "matchedCount":1,
        "modifiedCount":0
    }
}
```

##Remove User From Group `PATCH`
This endpoint removes the user from a group. I.e. It will remove the group from the users group array.

```
# route
PATCH https://api.acatar.com/users/:uid/remove/group/:groupUid

# example
PATCH https://api.acatar.com/users/561d4ca149ecd093355a1b9a/remove/group/561d6d23b8e42d498532801b
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the user
groupUid  | string  | The uid of the group you wish to remove the user from


####Example Request
```
curl "https://api.acatar.com/users/561d4ca149ecd093355a1b9a/remove/group/561d6d23b8e42d498532801b" /
    -X PATCH /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
```

```
// using fetch
fetch('https://api.acatar.com/users/561d4ca149ecd093355a1b9a/remove/group/561d6d23b8e42d498532801b', {
    method: 'PATCH',
    headers: {
        'Accept': 'application/vnd.acatar.20150825+json',
        'Authorization': 'Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...'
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
    url: 'https://api.acatar.com/users/561d4ca149ecd093355a1b9a/remove/group/561d6d23b8e42d498532801b',
    data: '{"groupUid":"361d4ca149ecd493355a1b9a"}',
    dataType: 'json',
    crossDomain: true,
    headers: {
        "Accept": "application/vnd.acatar.20150825+json",
        "Authorization": "Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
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

> Note: If you try to remove the user from a group that the user does not belong to, you will get the following response where the `modifiedCount` is 0:

```
{
    "status": 200,
    "payload": {
        "matchedCount":1,
        "modifiedCount":0
    }
}
```





