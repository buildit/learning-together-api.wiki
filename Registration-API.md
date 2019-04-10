## Endpoint
/api/users/register
## Payload
    {
      "FirstName": "John",
      "LastName": "Snow",
      "Username": "jsnow",
      "Password": "Password#1",
      "RoleId": "1",
      "LocationId" : "1"
    }
## Response
200 OK
## Notes
RoleId and LocationId are numeric ids, you can get a list using the [Roles](https://github.com/buildit/learning-together-api/wiki/Roles-API) and [Locations](https://github.com/buildit/learning-together-api/wiki/Locations-API) APIs