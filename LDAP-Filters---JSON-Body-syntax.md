LDAP filters are specified in the request body sent to a "/search/\<type\>" API endpoint.

The [keywords](https://github.com/Yevrag35/AD-RestAPI/blob/master/AD.Api.Ldap/Filters/FilterType.cs) for the different operations are:

| Keyword       | JSON Type     | Expected Values |
| ------------- |:-------------:| ------------ |
| __And__ | Object | Any (but no duplicate keys)
| __Or__ | Array | Any
| __Not__ | Object | 1x - Name/Value Pair
| __Nor__ | Array | Any
| __Band__ | Object | 1x - Name/Value Pair
| __Bor__ | Object | 1x - Name/Value Pair

Here are some examples of each:

# AND

Statements under must be ALL true.

```json
{
  "and": {
    "name": "John Do*",
    "mail": "*@contoso.com"
  }
}
```

# OR

An array of statements under where ANY are true.

```json
{
  "or": [
    { "name": "*Doe" },
    { 
      "and": {
        "mail": "john@*",
        "physicalDeliveryOfficeName": "The Burbs"
      }
    }
  ]
}
```

# NOT

An object which wraps a statement that must be NOT true.

```json
{
  "and": {
    "co": "US",
    "not": { "name": "That guy" }
  }
}
```

# NOR

(NOT + AND) - An array of statements that must ALL be NOT true.

```json
{
  "nor": [
    {
      "proxyAddresses": "*contoso.com"
    },
    {
      "proxyAddresses": "*doeindust*.com"
    },
    {
      "proxyAddresses": null
    }
  ]
}
```

# BAND

Bitwise AND Operator - Each bit (flag) specified of the property must be present.

```json
{
  "band": {
    "userAccountControl": 514   // Normal account AND Disabled
  }
}
```

# BOR

Bitwise OR operator - Any bit (flag) specified of the property must be present.

```json
{
  "bor": {
    "userAccountControl": 65538   // Password Never Expires OR Disabled
  }
}
```
