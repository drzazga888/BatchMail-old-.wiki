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