This guide demonstrates the syntax necessary for performing an edit operation on an Active Directory object using the [/edit](https://github.com/Yevrag35/AD-RestAPI/wiki/Endpoints#edit) endpoint.

The base JSON body syntax looks like:

```json
{
  "dn": "<DN of object to edit>",
  "edits": {
    // any edit operation keywords
  }
}
```

The edits JSON object can have any combination of the edit keywords added.

# Add

This indicates to add the specified value(s) to designated attributes.  No existing values are overwritten using this.

EXAMPLE

```json
{
  "dn": "CN=John Doe,DC=contoso,DC=com",
  "edits": {
    "add": {
      "proxyAddresses": [
        "smtp:additionalemail@thisplace.com",
        "smtp:anotheremail@wherever.com"
      ]
    }
}
```
