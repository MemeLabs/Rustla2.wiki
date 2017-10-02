This page describes API endpoints that require admin permissions to access.

## Resources

### Streams

Operations regarding streams.

### Users

Operations regarding users.

```
GET /users
```

#### Description

Gets all registered users.

#### Responses

| HTTP Code | Description | Schema
| --------- | ----------- | -----------
| 200       | OK          | Array\<User\>
| 401       | Forbidden   | No Content

#### Produces

  - `application/json`

## Definitions

### User

| Name     | Description | Schema
| -------  | ----------- | ------
| username |             | string
| service  |             | string
| channel  |             | string