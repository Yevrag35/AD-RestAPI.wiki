## Global Parameters

| Name              | Type      | Enum Values             | Default Value  | Description
| ----------------- | --------- | ----------------------- | -------------- | ----------   |
| domain            | string    |                         | _null_         | The domain the server should search in.
| includeDetails    | boolean   |                         | false          | Indicates the response should details about the LDAP query that was made.
| limit             | integer   |                         | 0              | Set the limit size of the query; 0 indicates 'no limit'.
| properties        | string[]  |                         | _null_         | A space (or '+') delimited list of additional properties that each found result should return with.
| scope             | string    | base, oneLevel, subtree | subtree        | The search scope the query is performed with.
| searchBase        | string    |                         | _null_         | The distinguishedName of the SearchBase the query should start at.
| sortBy            | string    |                         | name           | The property the results will sorted by.
| sortDir           | string    | asc, desc               | asc            | The sort direction.

# GET /search

Performs a generic search for any type of object with the optionally provided parameters.

# POST /search

Performs a scoped generic search with the specified filter query statement provided by the request body.

See [LDAP Filters JSON Body Syntax](https://github.com/Yevrag35/AD-RestAPI/wiki/LDAP-Filters---JSON-Body-syntax)

## Returns

### 200 OK
```json
{
  "host": "string",
  "request": {
    "filterUsed": "string",
    "limit": 0,
    "propertyCount": 0,
    "propertiesRequested": [
      "string"
    ]
  },
  "count": 1,
  "results": [
    {
      "property1": "value"
      ...
    }
  ]
}
```

### 400 BadRequest

The provided query parameters or filter statement body is malformed or invalid.

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "additionalProp1": "string",
  "additionalProp2": "string",
  "additionalProp3": "string"
}
```






