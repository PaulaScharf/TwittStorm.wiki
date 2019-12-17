# 0 Preface  


### Base URL  

The Base URL of the App is http://localhost:3000/.
All other URLs in this document depend on this root URL and need to be added to the end of this base URL.

---
## Map [/map]

**Request:**
```
GET /map{?timestamp}{?aoi}{?wtype}{?base}
GET /?{timestamp}&{aoi}&{?wtype}{?base}{radprod}{radClass}
```

+ Parameters
    + timestamp (type) - exact time for which data should be displayed
    + aoi - area of interest
    + wtype - type of weather to display (radar or warnings)
    + base - type of basemap
    + radProd - radar Product {ry,rw,sf}, rw by default
    + radClass - radar Classification method {dwd,quartiles}, dwd by default
    + mapZoom - zoom layer of map
    + mapCenter - center coordinates of map

**Response:** 200 (application/json)

```
HTTP 200
NICHT AKTUELL, FALSCH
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
  "tweetCollection": [ ],
  "rainRadar": {
    "_id": "5gfv...",
    "timestamp": ...,
  }
}
```

**Example Request:**
``` 
```   

**Example Response:**
``` 
``` 

---
## Animation of last timesteps [/animation]

**Request:**
```
GET /animation/{time}
```

+ Parameters
    + time - Start und Endzeitpunkt

**Response:** 200 (application/json)

```
HTTP 200
{
  ...
}
```

**Example Request:**
``` 
``` 

**Example Response:**
``` 
``` 

---
## Configuration [/config]

**Request:**
```
GET /config
```

**Response:** 200 (application/json)

```
HTTP 200
{
  ...
}
```
**Example Request:**
``` 
``` 

**Example Response:**
``` 
``` 

---
## User documentation / Help [/help]

**Request:**
```
GET /help
```

**Response:** 200 (application/json)

```
HTTP 200
{
  ...
}
```
**Example Request:**
``` 
``` 

**Example Response:**
``` 
``` 