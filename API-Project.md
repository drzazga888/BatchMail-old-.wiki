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
{
  "name": "STRING",
  "created_at": "STRING",
  "updated_at": "STRING",
  "template": {
    "id": "STRING",
    "name": "STRING",
    "bookmark": {
        "id": "STRING",
        "name": "STRING"
    }
  },
  "replacements": {
    "global": {
      "STRING": "STRING"
    },
    "email": {
      "TODO"
    }
  },
  "email-replacements"
  "recipients": [{
    "email": "STRING",
    "name": "STRING"
  }]
}
```

## `POST /api/project/`
## `GET /api/project/{project_id}/send/`
## `PUT /api/project/{project_id}/`
## `DELETE /api/project/{project_id}/`