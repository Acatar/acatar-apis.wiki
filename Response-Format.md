Calls to any Acatar API will always return data in `JSON` format. Moreover, the returned data will always have the same structure with the following properties:

#####Status
The status property is the numerical status code for this response. The code will indicate if the request was successful or not.

#####Message
The message property will contain an error message if the request was not successful. If the request was successful, the message property is either absent or set to null.

#####Payload
If the request was successful, the payload will contain the data requested. If the request was unsuccessful, the payload might contain an array of errors.


###Example Response (Success)

```JSON
{
    "status": 200,
    "message": null,
    "payload": {
      "key1": "value1",
      "key2": "value2"
    }
}
```

###Example Response (Failure)
```JSON
{
    "status": 400,
    "message": "endpont_post_failed",
    "payload": {
        "errors": ["error_reason_1", "error_reason_2"]
    }
}
```

> To see a list of all status codes that could be returned by our servers, check out [HTTP Status Codes](https://github.com/Acatar/acatar-apis/wiki/HTTP-Status-Codes)
