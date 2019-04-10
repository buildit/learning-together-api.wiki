## Endpoint
api/users/authenticate
## Payload
	{
	  "Username": "jsnow",
	  "Password": "Password#1"
	}
## Success Response
	{
	    "id": 1,
	    "username": "cposada",
	    "firstName": "Chris",
	    "lastName": "Posada",
	    "token": "token.willbe.here"
	}

## Failure Response
Error 400


	{
	    "message": "Username or password is incorrect"
	}

## Notes
Pop the token you get back in the header for any actions that require auth ie:  
`Authorization | Bearer token.willbe.here`