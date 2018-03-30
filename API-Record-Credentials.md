# Record credentials
## Get list of credentials
`GET /records/{id}/credentials?page=5&pagesize=10&sort=id-asc,description-desc,type-asc`

| parameter | explanation |
| --- | --- |
| page | The page of the results to return, if ommited returns page 1 |
| pagesize | How many items should be on each page, if ommited page size is infinite therefore all results are returned |
| queryContent | A search query on the record content |
| sort | A comma separated list of field names to sort (in this order) combined with the sort order (see example) |

### Response
| code | result |
| --- | --- |
| 200 | Everything was successful |

```json
{
  "paging": {
    "page": 5,
    "total": 20,
    "pagesize": 10
  },
  "results": [
    {
      "id": 1,
      "description": "This is for what that credential is",
      "type": "key|password"
    }
  ]
}
```

## Create new credential
`POST /records/{id}/credentials`

### Body
```json
{
    "description": "This is for what that credential is",
    "type": "key|password",
    "key?": "key if type=key",
    "password?": "password if type=password"
}
```

### Response
| code | result |
| --- | --- |
| 201 | Everything was successful, domain has been created |
| 422 | One of the required fields is missing, or key is invalid |

```json
{
    "id": 1,
    "description": "This is for what that credential is",
    "type": "key|password",
    "key?": "key if type=key"
}
```

## Delete credential
`DELETE /records/{id}/credentials/{id}`

### Response
| code | result |
| --- | --- |
| 204 | Everything was successful, the answer body is therefore empty |
| 404 | The given record id does not exist |

## Get single credential
`GET /records/{id}/credentials/{id}`

### Response
| code | result |
| --- | --- |
| 200 | Call was successful |
| 404 | The given record id does not exist |

```json
{
    "id": 1,
    "description": "This is for what that credential is",
    "type": "key|password",
    "key?": "key if type=key"
}
```

## Update credential
`PUT /records/{id}/credentials/{id}`

### Body
```json
{
    "description": "This is for what that credential is",
    "type": "key|password",
    "key?": "key if type=key",
    "password?": "password if type=password"
}
```
### Response
| code | result |
| --- | --- |
| 204 | Everything was successful, the answer body is therefore empty |
| 404 | The given domain id does not exist |
| 422 | One of the required fields is missing, or key is invalid |