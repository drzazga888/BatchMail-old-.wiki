# Headers

* `Accept: application/json`
* `Authorization: GOOGLE_ACCESS_TOKEN_JSON`

# Routes

## `GET /api/project/`

### Returns
```json
[{
  "id": "INT",
  "name": "STRING",
  "created_at": "STRING",
  "updated_at": "STRING",
  "template_name": "STRING",
  "bookmark_name": "STRING"
}]
```

## `GET /api/project/{project_id}/`
## `POST /api/project/`
## `POST /api/project/{project_id}/?action=send`
## `PUT /api/project/{project_id}/`
## `DELETE /api/project/{project_id}/`
## `GET /api/template/`

### Returns
```json
[{
  "id": "STRING",
  "name": "STRING",
}]
```

## `GET /api/template/{document_id}/`

### Returns
```json
[{
  "id": "STRING",
  "name": "STRING",
}]
```

## `GET /api/template/{document_id}/{bookmark_id}/`

### Returns
`"cc"`, `"to"` and `"subject"` may be not returned
```json
{
  "name": "STRING",
  "subject": "STRING",
  "to": [
    "STRING"
  ],
  "cc": [
    "STRING"
  ],
  "body": "STRING"
}
```

## `GET /api/saved-replacement/`
## `POST /api/saved-replacement/`
## `PUT /api/saved-replacement/{id}/`
## `DELETE /api/saved-replacement/{id}/`
## `GET /api/sent-project/`
## `GET /api/sent-project/{id}/`
## `DELETE /api/sent-project/{id}/`
## `GET /api/email/`
## `POST /api/email/`
## `PUT /api/email/{id}/`
## `DELETE /api/email/{id}/`