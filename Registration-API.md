# Register
## Endpoint
/api/users/register
## Payload
	{
	  "FirstName": "John",
	  "LastName": "Snow",
	  "Username": "jsnow4",
	  "Password": "Password#1",
	  "RoleId": "1",
	  "ImageUrl": "/api/images/4/16/19/318e9bba-bc46-49b7-9c0d-6d8433e65398.png",
	  "LocationId" : "1"
	}
## Response
userid (int)
## Notes
RoleId and LocationId are numeric ids, you can get a list using the [Roles](https://github.com/buildit/learning-together-api/wiki/Roles-API) and [Locations](https://github.com/buildit/learning-together-api/wiki/Locations-API) APIs

# Update
## Endpoint
**PUT** /api/users/**{id}**
## Payload
	{
	    "firstName": "Fname",
	    "lastName": "Lname",
	    "username": "fname.lname@wipro.com",
	    "password": null,
	    "roleId": 5,
	    "locationId": 1,
	    "imageUrl": "/api/images/4/18/19/d509ff89-7c2e-49d0-97b5-4c15445aff2e.jpg"
	}
## Response
200 OK
## Notes
Updates can only be made by the user (ie: the userId must match the logged in userId)  
Setting the password field to anything except null will change the user's password.  
[Roles](https://github.com/buildit/learning-together-api/wiki/Roles-API)  
[Locations](https://github.com/buildit/learning-together-api/wiki/Locations-API)