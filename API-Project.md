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
    "document_id": "STRING",
    "name": "STRING",
    "section": {
      "bookmark_id": "STRING",
      "name": "STRING"
    },
    "subject": "STRING",
    "body": "STRING",
    "to": [
      "STRING"
    ],
    "cc": [
      "STRING"
    ],
    "meta": "STRING"
  },
  "replacements": {
    "global": {
      "KEY": "VALUE"
    },
    "recipient_email": {
      "KEY": "RECIPIENT_EMAIL"
    },
    "recipient_name": {
      "KEY": "RECIPIENT_EMAIL"
    }
  }
}
```

## `POST /api/project/`
## `GET /api/project/{project_id}/send/`
## `PUT /api/project/{project_id}/`
## `DELETE /api/project/{project_id}/`