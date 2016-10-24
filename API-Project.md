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

### Returns
```json
[{
  "name": "STRING",
  "created_at": "STRING",
  "updated_at": "STRING",
  "template_id": "STRING",
  "template_name": "STRING",
  "bookmark_id": "STRING",
  "bookmark_name": "STRING",
  "replacements": {
    "STRING": "STRING"
  },
  "recipients": [
    "RECIPIENT_ID"
  ]
}]
```

## `POST /api/project/`
## `POST /api/project/{project_id}/?action=send`
## `PUT /api/project/{project_id}/`
## `DELETE /api/project/{project_id}/`