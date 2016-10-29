This API is based on REST with JSON responses.

## HTTP Headers

* `Accept: application/json`
* `Content-Type: application/json`
* `Cache-Control: no-cache`
* `Authorization: GOOGLE_ACCESS_TOKEN_JSON`

## Authorization

* You must send Access Token via `Authorization` header. If access token is not provided or is invalid then `401 Unauthorized` code is returned

### How to get it?

You could simply call
```javascript
gapi.auth2.getAuthInstance().currentUser.get().getAuthResponse()
```
while user is logged in and pass it to the `Authorization`...

Still trying to find the better way to handle this. Maybe I should read a bit more about OAuth2...

## GET

* if everything is ok than you will receive `200 OK` code
* if resource is not found than you'll receive `404 NOT FOUND` code

## How about safety?

To be honest, HTTPS is not used. I'm thinking about OpenSSL.