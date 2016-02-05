The returned payload from the [login api call](https://github.com/Acatar/acatar-apis/wiki/Authentication#example-authentication-endpoint) contains an `dateJwtAuthTokenExpires` property. After this date, the `jwtAuthToken` is no longer valid. Any attempt to access the api with an expired `jwtAuthToken` will result in HTTP 401 response with a message of `expired_authorization_token`.

For this reason, we provide an accompanying refresh token which is valid for a longer duration. You can use the refresh token to make a call to the [refresh token api endpoint](https://github.com/Acatar/acatar-apis/wiki/Refresh-Tokens#refreshtoken-endpoint) to receive a fresh token. This end point will return another `jwtAuthToken` which you can use in your future calls to the api.

Note: The `refreshToken` also has an expiry date associated with it, `dateRefreshTokenExpires`, after which the `refreshToken` is no longer valid. Any attempt to access the refresh api endpoint with an expired `refreshToken` will result in HTTP 401 response with a message of `expired_refresh_token`. At this point you have to access the login api endpoint again to receive a fresh pair of `jwtAuthToken` and `refreshToken`.

###RefreshToken Endpoint
```HTTP
POST https://api.uncompromising.education/jwtauthtoken/refresh
```

###Example Request
```Shell
curl "https://api.uncompromising.education/jwtauthtoken/refresh" /
    -X POST /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Content-Type: application/json" /
    -d '{"refreshToken":"REFRESH_TOKEN"}'
```

```JavaScript
// using fetch
fetch("https://api.uncompromising.education/jwtauthtoken/refresh", {
    method: "POST",
    body: '{"refreshToken":"REFRESH_TOKEN"}',
    headers: {
        "Accept": "application/vnd.acatar.20150825+json",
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
// using jQuery
$.ajax({
    type: "POST",
    url: "https://api.uncompromising.education/jwtauthtoken/refresh",
    data: '{"refreshToken":"REFRESH_TOKEN"}',
    dataType: "json",
    crossDomain: true,
    headers: {
        "Accept": "application/vnd.acatar.20150825+json",
        "Content-Type": "application/json"
    }
}).done(function (data, status, jqXhr) {
    console.log(data);
});
```

> Remember to replace REFRESH_TOKEN with the refreshToken received in the inital call to the login api endpoint

###Example Response (Success)
```JSON
{
    "status": 200,
    "payload": {
        "jwtAuthToken": "afdahdafkjhsdfgag1434nasdfq93n1krr...",
        "dateJwtAuthTokenExpires": "2015-10-13T17:45:55.220Z"
    }
}
```

###Example Response (Not Authorized)
```JSON
{
    "status": 401,
    "message": "expired_refresh_token"
}
```
