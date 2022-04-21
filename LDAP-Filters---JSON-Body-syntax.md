LDAP filters are specified in the request body sent to a [/search/*](https://github.com/Yevrag35/AD-RestAPI/wiki/Endpoints#search) API endpoint.

The [keywords](https://github.com/Yevrag35/AD-RestAPI/blob/master/AD.Api.Ldap/Filters/FilterType.cs) for the different operations are:

| Keyword       | JSON Type     | Expected Values |
| ------------- |:-------------:| ------------ |
| [__And__](#And) | Object | Any (but no duplicate keys)
| [__Or__](#Or) | Array | Any
| [__Not__](#Not) | Object | 1x - Name/Value Pair
| [__Nor__](#Nor) | Array | Any
| [__Band__](#Band) | Object | 1x - Name/Value Pair
| [__Bor__](#Bor) | Object | 1x - Name/Value Pair
| [__Recurse__](#Recurse) | Object | 1x - Name/Value Pair; __*Value must be distinguishedName*__

# Name/Value Pairs

These are the typical \<LDAP Property\> = \<Value\> entries that you expect in a query.  In the JSON body of a request, they would be normal property/value pairs in a JSON object.  Wildcards are accepted on the same properties that accept them in LDAP.

```json
{
  "name": "John Doe"
}
```
and its LDAP equivalent: <code>(name=John Doe)</code>

## Null values

When you want to query for property with a <code>null</code> value, the JSON body should include that property with a null value as well.  The API will serialize this:

```json
{ "mail": null }
```
into -> <code>(!(mail=*))</code>

---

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
Serialized: <code>(&(name=John Do*)(mail=*@contoso.com))</code>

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
Serialized: <code>(|(name=\*Doe)(&(mail=john@\*)(physicalDeliveryOfficeName=The Burbs)))</code>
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
Serialized: <code>(&(co=US)(!(name=That guy)))</code>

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
Serialized: <code>(&(!(proxyAddresses=\*contoso.com))(!(proxyAddresses=\*doeindust*.com))(!(!(proxyAddresses=\*))))</code>

# BAND

Bitwise AND Operator - Each bit (flag) specified of the property must be present.

```json
{
  "band": {
    "userAccountControl": 514   // Normal account AND Disabled
  }
}
```
Serialized: <code>(userAccountControl:1.2.840.113556.1.4.803:=514)</code>

# BOR

Bitwise OR operator - Any bit (flag) specified of the property must be present.

```json
{
  "bor": {
    "userAccountControl": 65538   // Password Never Expires OR Disabled
  }
}
```
Serialized: <code>(userAccountControl:1.2.840.113556.1.4.804:=65538)</code>

# RECURSE

A unique Extensible Match that looks up the ancestry of an object.  It is limited to filters that apply to a DistinguishedName (DN).  The example below shows a recursive group membership check.

```json
{
  "and": {
    "name": "John Doe",
    "recurse": {
      "memberOf": "CN=Some Group,OU=Security,DC=contoso,DC=com"
    }
  }
}
```
Serialized: <code>(&(name=John Doe)(memberOf:1.2.840.113556.1.4.1941:=CN=Some Group,OU=Security,DC=contoso,DC=com))
