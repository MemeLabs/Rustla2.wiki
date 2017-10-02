This page describes API endpoints that require admin permissions to access.

```
GET /users
```

##### Description

Gets all registered users.

##### Responses

| HTTP Code | Description | Schema
| --------- | ----------- | ------
| 200       | OK          | string
| 401       | Forbidden   | No Content

##### Produces

  - `application/json`