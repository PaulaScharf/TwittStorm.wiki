FORMAT: 1A

# TwittStorm API

TwittStorm API is an API to interact with our TwittStorm server.

# Group Data

Resources related to getting data.

## get map [/mapbox/{timestamp}]

+ Parameters
    + timestamp (type) - exact time for which data should be displayed

### our main UI page [GET]

- Response 200 (application/json)

	{
		"weatherPolygons": 
			[
				{ 
					"_id": "5bce...",
					"name": "rainEvents"
				},
				{ 
					"_id": "5bcf...",
					"name": "thunderEvents"
				}
			],
		"tweetCollection":
			[
			],
		"rainRadar":
			{
				"_id": "5gfv...",
				"timestamp": ...,
			}
	}