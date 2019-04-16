## Endpoint
api/disciplines/categories (give me all the categories)
## Response

	[
	    {
	        "name": "Professional Development",
	        "id": 1
	    },
	    {
	        "name": "Emotional Intelligence",
	        "id": 2
	    },
	    {
	        "name": "Teamwork",
	        "id": 3
	    },
	    {
	        "name": "Leadership",
	        "id": 4
	    },
	    {
	        "name": "Design",
	        "id": 5
	    },
	    {
	        "name": "Analytics",
	        "id": 6
	    },
	    {
	        "name": "Culture",
	        "id": 7
	    },
	    {
	        "name": "Agile / Lean",
	        "id": 8
	    },
	    {
	        "name": "Artificial Intelligence",
	        "id": 9
	    },
	    {
	        "name": "Technology",
	        "id": 10
	    }
	]	

## Endpoint
api/disciplines/**{id}** (give me the discpline **{id}**)
## Response
	    {
	        "name": "C#",
	        "id": 1
	    }
## Notes
No auth token required.