[Info](#Info) - [Update](#Update)
---
# Info
## Endpoint
api/users/{id} (give me details on the user with {id} )
## Response

	{
	    "id": 1,
	    "firstName": "Chris",
	    "lastName": "Posada",
	    "username": "cposada",
	    "password": null,
	    "roleId": 1,
	    "role": {
	        "name": "Creative Technologist",
	        "id": 1
	    },
	    "locationId": 1,
	    "location": {
	        "name": "Brooklyn",
	        "id": 1
	    },
	    "imageUrl": "/api/images/4/17/19/bfd9febc-a6a0-4dd1-abf1-1e06fe85acb1.png",
	    "userInterests": [],
	    "workshopsAttending": [
	        {
	            "workshopId": 1,
	            "name": "So you wanna do a design sprint?",
	            "imageUrl": null,
	            "startDate": "2019-04-11T17:02:00.87"
	        }
	    ],
	    "workshopsTeaching": [
	        {
	            "workshopId": 1,
	            "name": "So you wanna do a design sprint?",
	            "imageUrl": null,
	            "startDate": "2019-04-11T00:00:00"
	        },
	        {
	            "workshopId": 2,
	            "name": "How to be a pirate",
	            "imageUrl": null,
	            "startDate": "2019-04-11T00:00:00"
	        }
	    ]
	}
---

# Update
## Endpoint
PUT api/users/{id}
## Payload
	{
	    "firstName": "Fname",
	    "lastName": "LName",
	    "roleId": 5,
	    "locationId": 1,
	    "imageUrl": "/api/images/4/18/19/d509ff89-7c2e-49d0-97b5-4c15445affee.jpg"
	}