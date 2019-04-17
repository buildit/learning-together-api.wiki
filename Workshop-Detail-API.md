## Endpoint
api/workshops/{id}
## Response

	{
	    "id": 1,
	    "name": "So you wanna do a design sprint?",
	    "educatorId": 1,
	    "educator": {
	        "id": 1,
	        "firstName": "Chris",
	        "lastName": "Posada",
	        "username": "cposada",
	        "password": null,
	        "roleId": 1,
	        "role": null,
	        "locationId": 1,
	        "location": {
	            "name": "Brooklyn",
	            "id": 1
	        },
	        "imageUrl": "/api/images/4/16/19/7dbaa88c-da3c-4e58-b8dd-7209645dbc70.png",
	        "userInterests": [],
	        "workshopsAttending": [
	            {
	                "workshopId": 1,
	                "name": "So you wanna do a design sprint?",
	                "imageUrl": null
	            }
	        ],
	        "workshopsTeaching": [
	            {
	                "workshopId": 1,
	                "name": "So you wanna do a design sprint?",
	                "imageUrl": null
	            }
	        ]
	    },
	    "locationId": 1,
	    "location": {
	        "name": "Brooklyn",
	        "id": 1
	    },
	    "description": "Cable Pieces of Eight snow come about wench transom sloop hearties Pirate Round Cat o'nine tails. Draft marooned hearties clap of thunder Admiral of the Black ho weigh anchor Sink me sloop Cat o'nine tails. To go on account Barbary Coast loot draft topmast black spot lookout belaying pin tack scallywag.\n\nClap of thunder coffer Nelsons folly long clothes hang the jib loaded to the gunwalls lee gaff matey barkadeer. Hands cog Davy Jones' Locker trysail careen port clap of thunder spirits marooned draft. Scurvy chase weigh anchor squiffy plunder jack transom lanyard pressgang spike.\n\nClap of thunder long boat sutler avast jack execution dock bilge clipper nipperkin galleon. Grog keel broadside bilge water Arr ahoy reef hands Privateer brig. Provost yard cable coffer spirits lanyard cutlass gaff snow strike colors.",
	    "start": "2019-04-11T17:02:00.87",
	    "end": "2019-10-11T17:02:07.716",
	    "webex": "https://dogeplanet.com",
	    "imageUrl": null,
	    "room": null,
	    "workshopAttendees": [
	        {
	            "userId": 1,
	            "firstName": "Chris",
	            "lastName": "Posada",
	            "imageUrl": "/api/images/4/16/19/7dbaa88c-da3c-4e58-b8dd-7209645dbc70.png"
	        }
	    ]
	}

## Notes
No auth token required.