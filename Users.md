The `Users` endpoints are APIs related to operations on a user object. A user object has the following schema:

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

###Example User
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

###List Users `GET`
This endpoint returns all users for your institution

```
# route / example
GET https://api.acatar.com/users/
```