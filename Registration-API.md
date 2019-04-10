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
RoleId and LocationId are numeric ids, fetching a list of these TBD