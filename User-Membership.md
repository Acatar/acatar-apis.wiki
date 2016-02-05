The following endpoints correspond to a users `Memberships`:

* [Add Local Membership](https://github.com/Acatar/acatar-apis/wiki/User-Membership#add-local-membership-post)

###Local Membership
The process of [creating a user](https://github.com/Acatar/acatar-apis/wiki/Users#create-user-post) only creates a user object. It does not provide a way for the user to login.

Adding a Local Membership to a user leads to the user being added to the learning environment. It sets up the user to be able to login with an email id and a password. 

> IMPORTANT: Once a local membership is added for a user, it causes an email to be sent out to the user with instructions on how to set their password and how to log in to the learning environment. Only call this api after you have added the user to at least one course based group so that they see at least one course after they login. Check out the [Course Group Users](https://github.com/Acatar/acatar-apis/wiki/Course-Group-Users) endpoints for information on how to add users to groups.

## Add Local Membership `POST`

```HTTP
# route
POST https://api.uncompromising.education/users/:uid/memberships/local

# example
POST https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/memberships/local
```

Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the user you wish to add membership to

####Example Request
```Shell
curl "https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/memberships/local" /
    -X POST /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/memberships/local', {
    method: 'POST',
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

```JavaScript
// using jQuery
$.ajax({
    type: 'POST',
    url: 'https://api.uncompromising.education/users/561d4ca149ecd093355a1b9a/memberships/local',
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
```JSON
{
    "status": 200,
    "payload": {
        "matchedCount":1,
        "modifiedCount":1
    }
}
```

> Note: If you try to add membership to a user that already has a membership, you will receive the following response where the `modifiedCount` is 0:

```JSON
{
    "status": 200,
    "payload": {
        "matchedCount":1,
        "modifiedCount":0
    }
}
```