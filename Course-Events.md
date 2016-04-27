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
The following events are supported.

#### Roster Invitations
Invite a user to a specific course group (i.e. faculty, student). Invitations to users who do not already exist in acatar will automatically result in an account invitation being created, as well.

* **type**: clientRosterInvitations
* **permissions required to publish the event**: full control
* **default groups** (available in every course): faculty, student

Property | Type | Description
---------|------|------------
type | string | The event type that you are queueing
payload | object | The data associated with the event
payload.groupName | string | the roster group you are inviting users to
payload.usersToInvite | array | an array of user objects (`email` and `firstName` are required; `lastName` is optional)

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

* **type**: clientRosterCreateGroup
* **permissions required to publish the event**: full control

Property | Type | Description
---------|------|------------
type | string | The event type that you are queueing
payload | object | The data associated with the event
payload.name | string | A name for the group you are creating
payload.actions | array (string) | A list of actions/permissions this group is granted on the course

The following actions are supported:

Action | Description
-------|------------
read | Users in this group can view course content
write | Users in the group can view and author course content
fullControl | Users in this group can view and author course content. They can also manage permissions and delete content.
grade | Users in this group can access and edit grading features, such as student feedback


**Example body**
```JSON
{
    "type": "clientRosterCreateGroup",
    "payload": {
        "name": "TAs",
        "actions": ["write", "grade"]
    }
}
```

#### Edit a Roster Group
This event will result in an existing group being modified. Only name changes are supported at this time.

* **type**: clientRosterEditGroup
* **permissions required to publish the event**: full control

Property | Type | Description
---------|------|------------
type | string | The event type that you are queueing
payload | object | The data associated with the event
payload.oldGroup | object | The group information, as it exists now
payload.oldGroup.name | string | the name of the group, as it exists now
payload.newGroup | object | the group information, as you intend it to be after this event is processed
payload.newGroup.name | string | the name of the group, as you intend it to be

**Example body**
```JSON
{
    "type": "clientRosterEditGroup",
    "payload": {
        "oldGroup": {
            "name": "TAs"
        },
        "newGroup": {
            "name": "Teaching Assistants"
        }
    }
}
```

#### Progress Review Request
Request that a progress review be performed for course completeness and certificate issuance.

> NOTE: This event is not meaningful for all tenants. Specific subscribers must be registered for the course in order for clientProgressReviewRequest events to be consumed.

* **type**: clientProgressReviewRequest
* **Permissions required to publish the event**: read

Property | Type | Description
---------|------|------------
type | string | The event type that you are queueing
payload | object | The data associated with the event
payload.elementUids | array | An array of element uids that have SCORM packages in them and are relevant for review
payload.courseUid | string | the uid of the course that these elements are associated with

**Example body**
```JSON
{
    "type": "clientProgressReviewRequest",
    "payload": {
        "elementUids": ["56c365f53d3b97110b5545e5","56c365fd3d3b97110b5545ec"],
        "courseUid": "563bd982bb0ba113f5567533"
    }
}
```