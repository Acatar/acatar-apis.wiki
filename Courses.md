The following set of endpoints correspond to getting/listing Courses:

* [List All Courses](https://github.com/Acatar/acatar-apis/wiki/Courses#list-all-courses-get)
* [Get A Course](https://github.com/Acatar/acatar-apis/wiki/Courses#get-course-get)

Course Schema:

Property  | Type  | Description
-------|----|-------
_id  | string  | A globally unique identifier for this course
title  | string  | The title for the course
term  | string  | The term for the course
elementsOrder  | array  | A list element uid's that belong to this course
rosters  | array  | A list of rosters available for this course
faculty | array | A list of users who belong to the FACULTY group on this course
showRoster | boolean | Indicates whether a roster link will apear in the left navigation area for users
navLinks | array | A list of custom links for the left navigation area
tenantUid  | string  | The identifier for the tenant the course belongs to
meta  | object  | Metadata
meta.tags  | array  | tags/labels/keywords that can be used for searching and filtering

##List All Courses `GET`
This endpoint retrieves a list of all courses for a tenant.

```HTTP
# route
GET https://api.uncompromising.education/courses

# example
GET https://api.uncompromising.education/courses
```

####Example Request
```Shell
curl "https://api.uncompromising.education/courses
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/courses'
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
    url: 'https://api.uncompromising.education/courses'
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
            "_id": "565e497bf87c0c334c71421d",
            "tenantUid": "54ef3156703cc842c8b476c2",
            "term": "Course 1",
            "title": "Fall 2016",
            "elementsOrder": [
                "5660998ee039c24c1448659b",
                "56609983e039c24c1448658d",
                "566098f4e039c24c14486537"
            ],
            "rosters": [ "faculty", "student" ],
            "faculty": [
                {
                    "_id": "56252casd7bd3c9174b750fd",
                    "firstName": "Professor",
                    "lastName": "One",
                    "avatarColor": "blue",
                    "avatarUrl": null
                },
                {
                    "_id": "56252cceasdd3c9174b750fc",
                    "firstName": "Professor",
                    "lastName": "Two",
                    "avatarColor": "red",
                    "avatarUrl": null
                }
            ],
            "showRoster": true,
            "navLinks": [
                {
                    "name": "Google",
                    "url": "https://google.com",
                    "icon": "icon_link"
                }
            ],
            "meta": {
                "tags": ["tenant1"]
            }
        },
        {
            "_id": "565e497bf8asdf334c71421a",
            "tenantUid": "54ef3156703cc842c8b476c2",
            "term": "Course 2",
            "title": "Spring 2017",
            "elementsOrder": [
                "5660998ee039c24c1448659b",
                "56609983e039c24c1448658d"
            ],
            "rosters": [ "faculty", "student" ],
            "faculty": [
                {
                    "_id": "56252casd7asdq174b750fd",
                    "firstName": "Professor",
                    "lastName": "Three",
                    "avatarColor": "red",
                    "avatarUrl": null
                }
            ],
            "showRoster": true,
            "navLinks": [
                {
                    "name": "Twitter",
                    "url": "https://twitter.com",
                    "icon": "icon_link"
                }
            ],
            "meta": {
                "tags": ["tenant1"]
            }
        }
    ]
}
```
##Get Course `GET`
This endpoint retrieves a single Course

```HTTP
# route
GET https://api.uncompromising.education/courses/:uid

# example
GET https://api.uncompromising.education/courses/565e497bf8asdf334c71421a
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
uid  | string  | The uid of the course you wish to retrieve

####Example Request
```Shell
curl "https://api.uncompromising.education/courses/565e497bf8asdf334c71421a" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/courses/565e497bf8asdf334c71421a', {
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
    url: 'https://api.uncompromising.education/courses/565e497bf8asdf334c71421a',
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
        "_id": "565e497bf8asdf334c71421a",
        "tenantUid": "54ef3156703cc842c8b476c2",
        "term": "Course 2",
        "title": "Spring 2017",
        "elementsOrder": [
            "5660998ee039c24c1448659b",
            "56609983e039c24c1448658d"
        ],
        "rosters": [ "faculty", "student" ],
        "faculty": [
            {
                "_id": "56252casd7asdq174b750fd",
                "firstName": "Professor",
                "lastName": "Three",
                "avatarColor": "red",
                "avatarUrl": null
            }
        ],
        "showRoster": true,
        "navLinks": [
            {
                "name": "Twitter",
                "url": "https://twitter.com",
                "icon": "icon_link"
            }
        ],
        "meta": {
            "tags": ["tenant1"]
        }
    }
}
```
