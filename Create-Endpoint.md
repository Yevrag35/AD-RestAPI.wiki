The create endpoints are broken into 3 distinct controllers:

# [Group](https://github.com/Yevrag35/AD-RestAPI/wiki/Group-Create)
# [OrganizationalUnit](https://github.com/Yevrag35/AD-RestAPI/wiki/OU-Create)
# [User](https://github.com/Yevrag35/AD-RestAPI/wiki/User-Create)

---

# Global Query Parameters

All of the create endpoints allow for these query parameters in the request:

| Name              | Type      | Enum Values             | Default Value  | Description
| ----------------- | --------- | ----------------------- | -------------- | ----------   |
| domain            | string    |                         | _null_         | The domain or domain controller the server should use in the search.