# Domains
## Get list of domains
`GET /domains?page=5&pagesize=10&query=foo&sort=id-asc,name-desc,type-asc,records-asc`

| parameter | explanation |
| --- | --- |
| page | The page of the results to return, if ommited returns page 1 |
| pagesize | How many items should be on each page, if ommited page size is infinite therefore all results are returned |
| query | A search query |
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
      "name": "example.com",
      "type": "MASTER",
      "records": 21
    }
  ]
}
```

## Create new domain
`POST /domains`

### Body
```json
{
  "name": "example.com",
  "type": "MASTER"
}
```

### Response
| code | result |
| --- | --- |
| 201 | Everything was successful, domain has been created |
| 409 | A domain with that name already exists |
| 422 | One of the required fields is missing |

```json
{
  "id": 21,
  "name": "example.com",
  "type": "MASTER"
}
```

## Delete domain
`DELETE /domains/{id}`

### Response
| code | result |
| --- | --- |
| 204 | Everything was successful, the answer body is therefore empty |
| 404 | The given domain id does not exist |

## Get single domain
`GET /domains/{id}`

### Response
| code | result |
| --- | --- |
| 200 | Call was successful |
| 404 | The given domain id does not exist |

```json
{
  "id": 1,
  "name": "example.com",
  "type": "MASTER",
  "records": 21
}
```

## Get SOA information
`GET /domains/{id}/soa`

### Response
| code | result |
| --- | --- |
| 200 | Call was successful |
| 404 | The given domain id does not exist |

```json
{
  "primary": 1,
  "email": "example.com",
  "refresh": "MASTER",
  "retry": 21,
  "expire": 604800,
  "ttl": 86400,
  "serial": 2017121801
}
```

## Update SOA information
`PUT /domains/{id}/soa`

### Body
```json
{
  "primary": "ns1.example.com",
  "email": "hostmaster@example.com",
  "refresh": 3600,
  "retry": 900,
  "expire": 604800,
  "ttl": 86400
}
```
### Response
| code | result |
| --- | --- |
| 204 | Everything was successful, the answer body is therefore empty |
| 404 | The given domain id does not exist |
| 422 | One of the required fields is missing |