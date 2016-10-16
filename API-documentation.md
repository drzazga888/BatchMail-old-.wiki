API can be accesses via `/api`. You must provided Google Token ID to the `Authorization` header. Otherwise you will get a 401 Error - Unauthorized. This is only JSON api.

## GET /api/project/

Returns:
```json
[{
    "id": 23,
    "name": "Project name",
    "google_doc_id": "Google Doc ID",
    "section": 3,
    "created_at": "YYYY-mm-dd HH:mm:ss",
    "updated_at": "YYYY-mm-dd HH:mm:ss"
}, "..."]
```
## POST /api/project/

Parameters:
- name
- google_doc_id
- section

Returns:
```json
{
    "status": "ok"
}
```