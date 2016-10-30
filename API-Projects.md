## `GET /api/projects/`

### Returns
```json
[{
  "id": "INT",
  "name": "STRING",
  "created_at": "STRING",
  "updated_at": "STRING",
  "template": {
    "document_name": "STRING",
    "bookmark_name": "STRING"
  }
}]
```

## `GET /api/projects/{project_id}/`

### Returns
```json
{
  "name": "PROJECT_NAME",
  "user_id": "STRING",
  "created_at": "2016-10-30 12:32:12",
  "updated_at": "2016-10-30 12:32:12",
  "template": {
    "bookmark": {
      "name": "STRING",
      "id": "STRING"
    },
    "document": {
      "name": "STRING",
      "id": "STRING"
    },
    "body": "STRING",
    "to": [
      "STRING"
    ],
    "subject": "STRING",
    "meta": "..."
  },
  "recipients": [
    {
      "recipient": {
        "email": "recipient1@email.com",
        "name": "RECIPIENT_1_NAME"
      }
    }
  ],
  "replacements": [
    {
      "search": "KEY_1",
      "replacementable_type": "normal",
      "replacementable": {
        "replace_to": "VALUE_1"
      }
    },
    {
      "search": "KEY_2",
      "replacementable_type": "recipient_email",
      "replacementable": []
    },
    {
      "search": "KEY_3",
      "replacementable_type": "recipient_name",
      "replacementable": []
    }
  ]
}
```

## `POST /api/projects/`

### Parameters
`"template"` is not necessary. If provided `"document_id"` cannot be empty but `"bookmark_id"` may be ommited.
```json
{
  "name": "STRING",
  "template": {
    "document_id": "STRING",
    "bookmark_id": "STRING"
  }
}
```

### Returns

* `201 CREATED` - if resource was successfully created
```json
{
  "id": "INTEGER"
}
```
* `400 BAD REQUEST` - if error occurs
```json
{
  "code": "INTEGER",
  "message": "STRING"
}
```

## `GET /api/projects/{project_id}/send/`

### Returns
* `204 NO CONTENT` - if emails have been sent
* `400 BAD REQUEST` - if error occurs
```json
{
  "code": "INTEGER",
  "message": "STRING"
}
```

## `PUT /api/projects/{project_id}/`

### Parameters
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

### Returns
* `204 NO CONTENT` - data has been updated
* `400 BAD REQUEST` - if error occurs
```json
{
  "code": "INTEGER",
  "message": "STRING"
}
```

## `DELETE /api/projects/{project_id}/`

### Returns
* `204 NO CONTENT` - resource has been deleted
* `400 BAD REQUEST` - if error occurs
```json
{
  "code": "INTEGER",
  "message": "STRING"
}
```