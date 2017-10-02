This page describes API endpoints that require admin permissions to access.

### Resources

#### Streams

Operations regarding streams.

#### Users

Operations regarding users.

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

### Definitions

#### User

| Name    | Description | Schema
| ------- | ----------- | ------
| service |             | string
| channel |             | string