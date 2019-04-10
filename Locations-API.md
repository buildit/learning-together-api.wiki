## Endpoint
api/locations (give me all the locations)
## Response


	[
	    {
	        "name": "Buildit Brooklyn",
	        "id": 1
	    },
	    {
	        "name": "Doge Planet",
	        "id": 2
	    }
	]

## Endpoint
api/locations/**{id}** (give me the location **{id}**)
## Response
	    {
	        "name": "Buildit Brooklyn",
	        "id": 1
	    }
## Notes
No auth token required.