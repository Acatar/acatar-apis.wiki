After you have made the call to the [login api endpoint](https://github.com/Acatar/acatar-apis/wiki/Authentication#example-authentication-endpoint) and retrieved the **`jwtAuthToken`**, you need to include this token in an Authorization header for requests to any Acatar API.

The Authorization header should be in the following format:

```HTTP
Authorization: Bearer <token>
```

###Example Request With Authorization Header

```Shell
curl "https://api.uncompromising.education/users/" /
    -X GET /
    -H "Accept: application/vnd.acatar.20150825+json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```

```JavaScript
// using fetch
fetch("https://api.uncompromising.education/users/", {
    method: "GET",
    headers: {
        "Accept": "application/vnd.acatar.20150825+json",
        "Authorization": "Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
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
// using jquery
$.ajax({
    type: 'GET',
    url: 'https://api.uncompromising.education/users/',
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
