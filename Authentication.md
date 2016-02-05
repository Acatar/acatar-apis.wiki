## Service-to-Service Authentication

Use service-to-service authentication if you are developing a service that is from the perspective of an organization, rather than a single user. For instance, if you are writing a service to enroll students in courses, service-to-service is the way to go.

To access any Acatar APIs, you need an access token (`jwtAuthToken`). See examples below to retrieve this access token using your service username and password.

### Example Authentication Endpoint

```HTTP
POST https://[TENANT]-auth.uncompromising.education/api/login
```

> Note: **The endpoint hostname will be unique for every tenant / institution.** Please contact us to get information about the authentication endpoint for your institution.

### Example Request

```Shell
// using curl
curl "https://[TENANT]-auth.uncompromising.education/api/login" /
    -X POST /
    -H "Content-Type: application/json" /
    -d '{"userName":"YOUR_USERNAME","password":"YOUR_PASSWORD"}'
```

```JavaScript
// using fetch
fetch("https://[TENANT]-auth.uncompromising.education/api/login", {
    method: "POST",
    body: '{"userName":"YOUR_USERNAME","password":"YOUR_PASSWORD"}',
    headers: {
        "Content-Type": "application/json"
    }
}).then(function(response) {
    return response.json();
}).then(function(json) {
    console.log("parsed json", json);
}).catch(function(ex) {
    console.log("fetch failed", ex);
});
```

```JavaScript
//using jQuery
$.ajax({
    type: "POST",
    url: "https://[TENANT]-auth.uncompromising.education/api/login",
    data: '{"userName":"YOUR_USERNAME","password":"YOUR_PASSWORD"}',
    dataType: "json",
    crossDomain: true,
    headers: {
        "Content-Type": "application/json"
    }
}).done(function (data, status, jqXhr) {
    console.log(data);
});
```

> **DO NOT expose your userName and password to client applications. The ajax examples above are meant to get you started with exploring the api only.**


> Remember to replace `YOUR_USERNAME` & `YOUR_PASSWORD` with your service username and password.

###Example Response (Success)
```JSON
{
    "status": 200,
    "payload": {
        "jwtAuthToken": "afdahdafkjhsdfgag1434nasdfq93n1krr...",
        "dateJwtAuthTokenExpires": "2015-10-13T17:45:55.220Z",
        "refreshToken": "ljasdkjeljlkqw12lslakdl212lk3lk12n...",
        "dateRefreshTokenExpires": "2015-10-14T17:45:55.220Z"
    }
}
```

###Example Response (Not Authorized)
```JSON
{
    "status": 401,
    "message": "auth_login_incorrectUsernameOrPassword"
}
```

A call to the login api will return a `jwtAuthToken` and a `refreshToken` in the payload. The time at which the `jwtAuthToken` and `refreshToken` expires is also returned in the payload (`dateJwtAuthTokenExpires`, `dateRefreshTokenExpires`).

You need to use the `jwtAuthToken` for every api call that you make to any Acatar Api. Check out [Making Authenticated Api Calls](https://github.com/Acatar/acatar-apis/wiki/Making-Authenticated-API-Calls) for examples.

> Note: The `jwtAuthToken` is a short lived token. I.e. it expires in a short duration. The `refreshToken` is a token with a greater expiry time and is provided to retrieve a new `jwtAuthToken` after it expires. Check out the [Using Refresh Tokens](https://github.com/Acatar/acatar-apis/wiki/Using-Refresh-Tokens) section for more detail.
