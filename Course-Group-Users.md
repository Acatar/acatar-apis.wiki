The following set of endpoints correspond to adding/removing users to/from a group:

* [Get Users In A Group](https://github.com/Acatar/acatar-apis/wiki/Course-Group-Users#get-users-in-a-groups-get)
* [Add Users To A Group](https://github.com/Acatar/acatar-apis/wiki/Course-Group-Users#add-users-to-a-group-post)
* [Remove Users From A Group](https://github.com/Acatar/acatar-apis/wiki/Course-Group-Users#remove-users-from-a-group-delete)

[Creating a User](https://github.com/Acatar/acatar-apis/wiki/Users#create-user-post) and [Adding Local Membership](https://github.com/Acatar/acatar-apis/wiki/User-Membership#add-local-membership-post) is not sufficient to enroll a student in a course. A user also needs to be added to a specific course based student group for the user to have access to that course. You can use the following APIs to add or remove users to or from any group.

> If you're not sure what group to add users to, check out the [Course Groups](https://github.com/Acatar/acatar-apis/wiki/Groups) endpoint to retrieve a list of groups.

##Get Users In A Groups `GET`
This endpoint retrieves a list of users for a course group.

```HTTP
# route
GET https://api.uncompromising.education/courses/:courseUid/groups/:groupUid/users

# example
GET https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
courseUid  | string  | The uid of the course to which the group belongs
groupUid  | string  | The uid of the group

####Example Request
```Shell
curl "https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users', {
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
    url: 'https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users',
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
            "_id": "55ef3156703cc842c8b476b4",
            "email": "jane.doe@institution.com",
            "firstName": "Jane",
            "lastName": "Doe",
            "tenantUid": "55ef3156703cc842c8b476b3",
            "links": [{"title": "Facebook", "link": "www.facebook.com/janedoe"}],
            "aboutMe": "Student at some institution",
            "headline": "Engineering student at institution",
            "location": "Pittsburgh, PA",
            "avatarColor": "blue",
            "avatarUrl": null
        },
        {
            "_id": "55ef3156703cc842c8b476b5",
            "email": "john.doe@institution.com",
            "firstName": "John",
            "lastName": "Doe",
            "tenantUid": "55ef3156703cc842c8b476b3",
            "links": [{"title": "Twitter", "link": "www.twitter.com/John"}],
            "aboutMe": "Student1 at some institution",
            "headline": "Arts student at institution",
            "location": "Pittsburgh, PA",
            "avatarColor": "red",
            "avatarUrl": null
        }
    ]
}
```

##Add User(s) To A Group `POST`
This endpoint adds users to a group.
>Note: The endpoint accepts an array of users to add. If you want to add only one user, ensure that the array contains just one user.

```HTTP
# route
POST https://api.uncompromising.education/courses/:courseUid/groups/:groupUid/users

# example
POST https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
courseUid  | string  | The uid of the course to which the group belongs
groupUid  | string  | The uid of the group

####Example Request
```Shell
curl "https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users" /
    -X POST /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"users": ["55ef3156703cc842c8b476b4", "55ef3156703cc842c8b476b5"]}'
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users', {
    method: 'POST',
    body: '{"users": ["55ef3156703cc842c8b476b4", "55ef3156703cc842c8b476b5"]}',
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
    url: 'https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users',
    data: '{"users": ["55ef3156703cc842c8b476b4", "55ef3156703cc842c8b476b5"]}',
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

#### Example Response `202`
> Note in previous versions, this endpoint returned a `200` and `queuedCount` was `modifiedCount`.

```JSON
{
    "status": 202,
    "payload": {
        "matchedCount": 2,
        "queuedCount": 2
    }
}
```

##Remove User(s) From A Group `DELETE`
This endpoint removes users from a group.
>Note: The endpoint accepts an array of users to remove. If you want to remove only one user, ensure that the array contains just one user.

```HTTP
# route
DELETE https://api.uncompromising.education/courses/:courseUid/groups/:groupUid/users

# example
DELETE https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
courseUid  | string  | The uid of the course to which the group belongs
groupUid  | string  | The uid of the group


####Example Request
```Shell
curl "https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users" /
    -X DELETE /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"users": ["55ef3156703cc842c8b476b4"]}'
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users', {
    method: 'DELETE',
    body: '{"users": ["55ef3156703cc842c8b476b4"]}',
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
    url: 'https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1/users',
    data: '{"users": ["55ef3156703cc842c8b476b4"]}',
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

#### Example Response `202`
> Note in previous versions, this endpoint returned a `200` and `queuedCount` was `modifiedCount`.

```JSON
{
    "status": 202,
    "payload": {
        "matchedCount": 1,
        "queuedCount": 1
    }
}
```