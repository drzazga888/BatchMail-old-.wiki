API can be accesses via `/api`. You must provided Google Token ID to the `Authorization` header. Otherwise you will get a 401 Error - Unauthorized. This is only JSON api.

## GET /api/project/

Returns:
    `[{
        "id": INT,
        "name": STRING
        "google_doc_id": STRING.
        "section": INT,
        "created_at": STRING.
        "updated_at": STRING
    }, ...]`

## POST /api/project/

Parameters:
- name
- google_doc_id
- section

Returns:
    `{
        "status": "ok"
    }`