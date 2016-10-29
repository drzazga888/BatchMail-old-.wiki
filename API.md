## Headers

* `Accept: application/json`
* `Content-Type: application/json`
* `Authorization: GOOGLE_ACCESS_TOKEN_JSON`

## Authorization

* You must send Access Token via `Authorization` header. If access token is not provided or is invalid then `401 Unauthorized` code is returned

## GET

* if everything is ok than you will receive `200 OK` code
* if resource is not found than you'll receive `404 NOT FOUND` code