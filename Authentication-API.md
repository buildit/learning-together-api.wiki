## Endpoint
api/users/authenticate
## Payload
	{
	  "Username": "jsnow",
	  "Password": "Password#1"
	}
## Successful Response
	{
	    "id": 1,
	    "username": "cposada",
	    "firstName": "Chris",
	    "lastName": "Posada",
	    "token": "token.willbe.here"
	}
## Notes
Pop the token you get back in the header for any actions that require auth ie:  
`Authorization | Bearer token.willbe.here`