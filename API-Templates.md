## `GET /api/templates/`

### Returns
```json
[{
  "id": "STRING",
  "name": "STRING",
}]
```

## `GET /api/templates/{document_id}/`

### Returns
```json
[{
  "id": "STRING",
  "name": "STRING",
}]
```

## `GET /api/templates/{document_id}/{bookmark_id}/`

### Returns
`"cc"`, `"to"`, `"meta"` and `"subject"` may be not returned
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
  "body": "STRING",
  "meta": "STRING"
}
```
