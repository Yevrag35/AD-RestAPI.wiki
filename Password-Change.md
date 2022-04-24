# PUT /password/change

Performs a "Change Password" operation on the specified account.  Different from "resetting", changing the password requires also supplying the old password.  There is less security around Change Password operations as the requester already has "authenticate"-able knowledge in the old password.

## Query Parameters

See [password query parameters](https://github.com/Yevrag35/AD-RestAPI/wiki/Endpoints#Password)

## Body Syntax

```json
{
    "dn": "<DN of the user to change>",
    "encrypted": false,
    "current": "<Base64-encoded CURRENT password>",
    "new": "<Base64-encoded NEW password>"
}
```
### Required Body Parameters

| Name        | Type    | Description
| ----------- | ------- | ---------------
| dn          | string  | The Distinguished Name of the account to change.
| current     | string  | The Base64-encoded current password of the account.
| new         | string  | The Base64-encoded new password to change to.

### Optional Body Parameters

| Name        | Type    | Default Value | Description
| ----------- | ------- | ------------- | -----------
| encrypted   | boolean | false         | Indicates whether the password is __encrypted__.  If <code>true</code>, then the server will attempt to decrypt it using certificate-key-based encryption.