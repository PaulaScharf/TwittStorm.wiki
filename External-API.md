FORMAT: 1A

# TwittStorm API

TwittStorm API is an API to interact with our TwittStorm server.


## Base URL  

Base URL of the Api is http://localhost:3000/api/v1

## get map [/mapbox/{timestamp}]

- Request
```
GET /external/v1/mapbox/{timestamp}

{
     aoi: { [40,50],
            [50,60]
          }
}
```

+ Parameters
    + timestamp (type) - exact time for which data should be displayed

- Response 200 (application/json)

```
HTTP 200 {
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
```