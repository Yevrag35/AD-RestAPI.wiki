# GET /search/computer

Performs a computer search with the optionally provided parameters.

## Parameters

See [global search parameters](https://github.com/Yevrag35/AD-RestAPI/wiki/Search#global-query-parameters)

# POST /search/computer

Performs a scoped computer search with the specified filter query statement provided by the request body.

## Parameters

See [global search parameters](https://github.com/Yevrag35/AD-RestAPI/wiki/Search#global-query-parameters)

## Body Syntax

See [LDAP Filters JSON Body Syntax](https://github.com/Yevrag35/AD-RestAPI/wiki/LDAP-Filters---JSON-Body-syntax)

# Returns

## 200 OK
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

## 400 BadRequest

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