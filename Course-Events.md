Course events allow users to queue/publish course-specific events that will be processed by services that subscribe to the given events.

## Create Event `POST`
This endpoint adds an event to the event queue.

```HTTP
# route
POST https://api.uncompromising.education/courses/:uid/events

# example
POST https://api.uncompromising.education/courses/563bd982bb0ba113f5567533/events
```

#### Example Request
```Shell
curl "https://api.uncompromising.education/courses/563bd982bb0ba113f5567533/events" /
    -X POST /
    -H "Accept: application/vnd.acatar.20160412+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..." /
    -H "Content-Type: application/json" /
    -d '{"type":"clientRosterInvitations","payload":{"groupName":"student","usersToInvite":[{"email":"jane.doe@institution.com","firstName":"Jane","lastName":"Doe"}]}}'
```

```JavaScript
// using fetch
fetch('https://api.uncompromising.education/courses/563bd982bb0ba113f5567533/events', {
    method: 'POST',
    body: '{"type":"clientRosterInvitations","payload":{"groupName":"student","usersToInvite":[{"email":"jane.doe@institution.com","firstName":"Jane","lastName":"Doe"}]}}',
    headers: {
        'Accept': 'application/vnd.acatar.20160412+json',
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
    url: 'https://api.uncompromising.education/courses/563bd982bb0ba113f5567533/events',
    data: '{"type":"clientRosterInvitations","payload":{"groupName":"student","usersToInvite":[{"email":"jane.doe@institution.com","firstName":"Jane","lastName":"Doe"}]}}',
    dataType: 'json',
    crossDomain: true,
    headers: {
        "Accept": "application/vnd.acatar.20160412+json",
        "Authorization": "Bearer afdahdafkjhsdfgag1434nasdfq93n1krr...",
        "Content-Type": "application/json"
    }
}).done(function (data, status, jqXhr) {
    console.log(data);
});
```

#### Example Response 201
The response, if successful, will be a `201` and include the `uid` of the event that was queued.

```JSON
{
    "status": 201,
    "payload": {
        "insertedUid": "561d4ca149ecd093355a1b9a"
    }
}
```

### Supported Events
The following events are supported. The `type` is 

#### Roster Invitations
Invite a user to a specific course group (i.e. faculty, student)

* **type**: clientRosterInvitations
* **permissions required to publish the event**: full control
* **default groups** (available in every course): faculty, student

**Example body**
```JSON
{
    "type": "clientRosterInvitations",
    "payload": {
        "groupName": "student",
        "usersToInvite": [
            {
                "email": "jane.doe@acatar.com",
                "firstName": "Jane",
                "lastName": "Doe"
            }
        ]
    }
}
```

#### Create a New Roster Group
Every course has `faculty` and `student` groups by default. This event will result in additional groups being added to a course.

**type**: clientRosterCreateGroup
**permissions required to publish the event**: full control

Example body
```JSON
{
    "type": "clientRosterCreateGroup",
    "payload": {

    }
}
```

#### Edit a Roster Group
This event will result in an existing group being modified, such as changing the name.

**type**: clientRosterEditGroup
**permissions required to publish the event**: full control

Example body
```JSON
{
    "type": "clientRosterEditGroup",
    "payload": {

    }
}
```

#### Progress Review Request
Request that a progress review be performed for course completeness and certificate issuance.

**type**: clientProgressReviewRequest
**Permissions required to publish the event**: read

> NOTE: This event is not meaningful for all tenants. Specific subscribers must be registered for the course in order for clientProgressReviewRequest events to be consumed.

Example body
```JSON
{
    "type": "clientProgressReviewRequest",
    "payload": {

    }
}
```
