# Create

The create endpoints are broken into 3 distinct controllers:

## [Group](https://github.com/Yevrag35/AD-RestAPI/wiki/Group-Create)
## [OrganizationalUnit](https://github.com/Yevrag35/AD-RestAPI/wiki/OU-Create)
## [User](https://github.com/Yevrag35/AD-RestAPI/wiki/User-Create)

---

## Create Query Parameters

All of the create endpoints allow for these query parameters in the request:

| Name              | Type      | Enum Values             | Default Value  | Description
| ----------------- | --------- | ----------------------- | -------------- | ----------   |
| domain            | string    |                         | _null_         | The domain or domain controller the server should use in the search.

---

# Delete

Deletes an object from Active Directory.

## Query Parameters

| Name              | Type      | Enum Values             | Default Value  | Description
| ----------------- | --------- | ----------------------- | -------------- | ----------   |
| dn[*](https://github.com/Yevrag35/AD-RestAPI/wiki/Endpoints#asterisk)                | string    |                         | N/A         | The domain or domain controller the server should use in the search.
| domain            | string    |                         | _null_         | The domain or domain controller the server should use in the search.

---

# Edit

---

# Move

---

# Rename

---

# Search

The search endpoint is broken into 4 distinct controllers:

## [Computer](https://github.com/Yevrag35/AD-RestAPI/wiki/Computer-Query)
## [Generic](https://github.com/Yevrag35/AD-RestAPI/wiki/Generic-Search)
## [Group](https://github.com/Yevrag35/AD-RestAPI/wiki/Group-Query)
## [User](https://github.com/Yevrag35/AD-RestAPI/wiki/User-Query)

---

## Search Query Parameters

All of the search endpoints allow for these query parameters in the request:

| Name              | Type      | Enum Values             | Default Value  | Description
| ----------------- | --------- | ----------------------- | -------------- | ----------   |
| domain            | string    |                         | _null_         | The domain or domain controller the server should use in the search.
| includeDetails    | boolean   |                         | false          | Indicates the response should details about the LDAP query that was made.
| limit             | integer   |                         | 0              | Set the limit size of the query; 0 indicates 'no limit'.
| properties        | string[]  |                         | _null_         | A space (or '+') delimited list of additional properties that each found result should return with.
| scope             | string    | base, oneLevel, subtree | subtree        | The search scope the query is performed with.
| searchBase        | string    |                         | _null_         | The distinguishedName of the SearchBase the query should start at.
| sortBy            | string    |                         | name           | The property the results will sorted by.
| sortDir           | string    | asc, desc               | asc            | The sort direction.

---

### Asterisk

* = Required Parameter