[Create](#Create) - [List](#List)

***

# Create
## Endpoint
api/workshops/create

## Payload
	{
	    "name": "Test Two",
	    "locationId": 1,
	    "description": "Blep.",
	    "start": "2019-04-11T17:02:00.87",
	    "end": "2019-10-11T17:02:07.716",
	    "webex": "https://dogeplanet.com",
	    "imageUrl": "/api/images/bleh.png",
	    "categoryId": 1,
	    "room": "White"
	}

## Response
workshop id (int)
## Notes
Educator will be auto-populated as the logged-in user.  
[Locations](https://github.com/buildit/learning-together-api/wiki/Locations-API)  
[Categories](https://github.com/buildit/learning-together-api/wiki/Disciplines-API)

***

# List
## Endpoints
api/workshops  
api/workshops/filter?categoryId=**1**  
api/workshops/filter?startDate=**2018-04-11T00:00:00**&endDate=**2020-04-11T00:00:00**  
api/workshops/filter?categoryId=**1**&startDate=**2018-04-11T00:00:00**&endDate=**2020-04-11T00:00:00**  
## Response

	[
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
	            "userInterests": []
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
	        "workshopUsers": null
	    },
	    {
	        "id": 2,
	        "name": "How to be a pirate",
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
	            "userInterests": []
	        },
	        "locationId": 1,
	        "location": {
	            "name": "Brooklyn",
	            "id": 1
	        },
	        "description": "Haul wind flogging coxswain measured fer yer chains American Main belaying pin wench schooner Admiral of the Black parley. Walk the plank hempen halter ahoy jack hearties Cat o'nine tails wench flogging run a rig lee. Shiver me timbers mizzenmast list rope's end boatswain crimp Spanish Main landlubber or just lubber hands run a shot across the bow.\n\nCackle fruit capstan Yellow Jack swab brigantine careen quarterdeck grog keelhaul Blimey. Jib Admiral of the Black Brethren of the Coast clipper landlubber or just lubber broadside holystone chase fire ship ahoy. Come about coxswain dance the hempen jig ballast sloop mizzenmast tack fore maroon holystone.\n\nAft loot pinnace ye pink interloper pillage piracy bilge gaff. Black jack careen fire ship hail-shot black spot execution dock reef sails run a shot across the bow yawl quarterdeck. Chain Shot Blimey capstan jib nipperkin Brethren of the Coast take a caulk keelhaul prow draught.\n\n",
	        "start": "2019-04-11T17:02:00.87",
	        "end": "2019-10-11T17:02:07.716",
	        "webex": "https://dogeplanet.com",
	        "imageUrl": null,
	        "workshopUsers": null
	    }
	    ]
## Notes
[Categories](https://github.com/buildit/learning-together-api/wiki/Disciplines-API)