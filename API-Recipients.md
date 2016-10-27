## `GET /api/recipients/`

### Returns
```json
[{
  "email": "STRING",
  "name": "STRING"
}]
```

## `POST /api/recipients/`

### Parameters
```json
{
  "email": "STRING",
  "name": "STRING"
}
```

### Returns
* `204 NO CONTENT` - if resource was successfully created
* `400 BAD REQUEST` - if error occurs
```json
{
  "code": "INTEGER",
  "message": "STRING"
}
```

## `PUT /api/recipients/{email}/`

### Parameters
```json
{
   "name": "STRING"
}
```

### Returns
* `204 NO CONTENT` - if resource was successfully replaced
* `400 BAD REQUEST` - if error occurs
```json
{
  "code": "INTEGER",
  "message": "STRING"
}
```

## `DELETE /api/recipients/{email}/`

### Returns
* `204 NO CONTENT` - if resource was successfully deleted
* `400 BAD REQUEST` - if error occurs
```json
{
  "code": "INTEGER",
  "message": "STRING"
}
```