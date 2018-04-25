# Remote

## Get client ip
`GET /remote/ip`

This call returns the ip of the client. This can e.g. be used for dynamic DNS Clients.

### Response
| code | result |
| --- | --- |
| 200 | Everything okay |

```json
{
  "ip": "1.2.3.4"
}
```

## Update record with password
`GET /remote/updatepw?record=10&content=foo-bar-baz&password=supersecret`

| parameter | explanation |
| --- | --- |
| record | The id of the record to update |
| content | The new content |
| password | The password used for authentication |

### Response
| code | result |
| --- | --- |
| 204 | Everything okay, therefore content is empty |
| 403 | No permission for the given record |
| 404 | Record does not exist |
| 422 | One of the required arguments is missing |