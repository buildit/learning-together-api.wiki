## Endpoint
api/disciplines (give me all the disciplines)
## Response


	[
	    {
	        "name": "C#",
	        "id": 1
	    },
	    {
	        "name": "Java",
	        "id": 2
	    }
	]

## Endpoint
api/disciplines/**{id}** (give me the location **{id}**)
## Response
	    {
	        "name": "C#",
	        "id": 1
	    }
## Notes
No auth token required.