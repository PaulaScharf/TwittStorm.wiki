# TwittStorm API

TwittStorm API is an API to interact with our TwittStorm server.


### Base URL  

Base URL of the API is http://localhost:3000/api/v1

## Map [/map]

- Request
```
GET /api/v0/map{?timestamp}{?aoi}{?wtype}{?base}
GET /api/v0/?{timestamp}&{aoi}&{?wtype}{?base}{radprod}{radClass}
```

+ Parameters
    + timestamp (type) - exact time for which data should be displayed
    + aoi - area of interest
    + wtype - type of weather to display (radar or warnings)
    + base - type of basemap
    + radProd - radar Product {sf,rw,ry}, rw by default
    + radClass - radar Classification method {dwd,quartiles}, dwd by default
    + mapZoom - zoom layer of map
    + mapCenter - center coordinates of map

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
---

## Animation of last timesteps [/animation]

- Request
```
GET /api/v0/animation/{time}
```

+ Parameters
    + time - Start und Endzeitpunkt

- Response 200 (application/json)

```
HTTP 200 {
                ???
	  }
```
---

## Help-page [/help]

- Request
```
GET /api/v0/help
```

- Response 200 (application/json)

```
HTTP 200 {
                ???
	  }
```