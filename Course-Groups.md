The `Course Groups` endpoints are APIs related to groups in the application:

* [List Course Groups](https://github.com/Acatar/acatar-apis/wiki/Course-Groups#list-course-groups-get)
* [Get Course Group](https://github.com/Acatar/acatar-apis/wiki/Course-Groups#get-course-group-get)
* [Create Course Group](https://github.com/Acatar/acatar-apis/wiki/Course-Groups#create-course-group-post)
* [Edit Course Group](https://github.com/Acatar/acatar-apis/wiki/Course-Groups#edit-course-group-patch)


Group Schema:

Property  | Type  | Description
-------|----|-------
_id  | string  | A globally unique identifier for this group
name  | string  | The name of the group
type  | string  | The type of the group ('STUDENT', 'FACULTY' or 'OTHER')
description  | string  | The description of the group
courseUid  | string  | The identifier for the course the group belongs to
tenantUid  | string  | The identifier for the tenant the group belongs to
meta  | object  | Metadata
meta.tags  | array  | tags/labels/keywords that can be used for searching and filtering

####Example Group
```JSON
{
    "_id":"25ef3156703cc842c8b476b1",
    "name":"Student",
	"type":"STUDENT",
    "description":"Student group for course - Course1",
    "courseUid":"55ef3156703cc842c8b476c3",
    "tenantUid":"54ef3156703cc842c8b476c2",
    "meta": {
        "tags": ["tenant1"]
    }
}
```

> Note: When a course is created a STUDENT and a FACULTY course group is automatically created.

##List Course Groups `GET`
This endpoint retrieves all Course Groups.

```HTTP
# route
GET https://api.uncompromising.education/courses/:courseUid/groups/

# example
GET https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
courseUid  | string  | The uid of the course for which the groups should be retrieved

####Example Request
```Shell
curl "https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/', {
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
    url: 'https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/',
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
            "_id":"25ef3156703cc842c8b476b1",
            "name":"Student",
			"type":"STUDENT",
            "description":"Student group for Course1",
            "courseUid":"55ef3156703cc842c8b476c3",
            "tenantUid":"54ef3156703cc842c8b476c2",
            "meta": {
                "tags": ["tenant1"]
            }
        },
        {
            "_id":"25ef3156703cc842c8b476b2",
            "name":"Faculty",
			"type":"FACULTY",
            "description":"Faculty group for Course1",
            "courseUid":"55ef3156703cc842c8b476c3",
            "tenantUid":"54ef3156703cc842c8b476c2",
            "meta": {
                "tags": ["tenant1"]
            }
        },
    ]
}
```

##Get Course Group `GET`
This endpoint retrieves a single Course Group

```HTTP
# route
GET https://api.uncompromising.education/courses/:courseUid/groups/:groupUid

# example
GET https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
courseUid  | string  | The uid of the course to which the group belongs
groupUid  | string  | The uid of the group you wish to retrieve

####Example Request
```Shell
curl "https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1', {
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
    url: 'https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1',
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
        "_id":"25ef3156703cc842c8b476b1",
        "name":"Student",
		"type":"STUDENT",
        "description":"Student group for Course1",
        "courseUid":"55ef3156703cc842c8b476c3",
        "tenantUid":"54ef3156703cc842c8b476c2",
        "meta": {
            "tags": ["tenant1"]
        }
    }
}
```

##Create Course Group `POST`
This endpoint creates a Course Group.
The body of your request should include a [Group](https://github.com/Acatar/acatar-apis/wiki/Groups#example-group).  
Note: The `courseUid` and the `tenantUid` will be auto-poulated. The `meta` field is optional.
Also, on creation of a Course, the STUDENT and FACULTY course groups are automatically created.
This endpoint can only used be to create extra groups of type `OTHER`.

```HTTP
# route
POST https://api.uncompromising.education/courses/:courseUid/groups

# example
POST https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups
```

####Example Request
```Shell
curl "https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups" /
    -X POST /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"name":"Some Other Group","description":"Some Other Group for course1"}'
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups', {
    method: 'POST',
    body: '{"name":"Some Other Group","description":"Some Other Group for course1"}',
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
    url: 'https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups',
    data: '{"name":"Some Other Group","description":"Some Other Group for course1"}',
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

####Edit Course Group `PATCH`
This endpoint updates fields on an existing Course Group. Note: Only the `name` and `description` can be modified through this api.

```HTTP
# route
PATCH https://api.uncompromising.education/courses/:courseUid/groups/:groupUid

# example
PATCH https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1
```

#####Parameters
Name  | Type  | Description
---- | ---- | -------
courseUid  | string  | The uid of the course to which the group belongs
groupUid  | string  | The uid of the group you wish to edit

####Example Request
```Shell
curl "https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1" /
    -X PATCH /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"name":"Students", "description":"Students for course2"}'
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1', {
    method: 'PATCH',
    body: '{"name":"Students", "description":"Students for course2"}',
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
    url: 'https://api.uncompromising.education/courses/55ef3156703cc842c8b476c3/groups/25ef3156703cc842c8b476b1',
    data: '{"name":"Students", "description":"Students for course2"}',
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
