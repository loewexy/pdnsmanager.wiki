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