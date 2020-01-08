# 0 Preface
 
This is the Permalink documentation for our TwittStorm - dynamic weather data system.  
This documentation consists of our four main pages:  
  
[1. Map](https://github.com/PaulaScharf/TwittStorm/wiki/Permalink#1-map-map)  
[2. Animation](https://github.com/PaulaScharf/TwittStorm/wiki/Permalink#2-animation-of-last-timesteps-animation)  
[3. Configuration](https://github.com/PaulaScharf/TwittStorm/wiki/Permalink#3-configuration-config)  
[4. User documentation](https://github.com/PaulaScharf/TwittStorm/wiki/Permalink#4-user-documentation--help-help)  

### Base URL  

The Base URL of the App is http://localhost:3000/.
All other URLs in this document depend on this root URL and need to be added to the end of this base URL.

---
# 1 Map [/map]

**Request:**
```
GET /map{?timestamp}{?aoi}{?wtype}{?base}
GET /?{timestamp}&{aoi}&{?wtype}{?base}{radprod}{radClass}
```

+ Parameters
    + timestamp (type) - exact time for which data should be displayed - Epoch milliseconds
    + aoi - area of interest
    + wtype - type of weather to display (radar or warnings)
    + base - type of basemap
    + radProd - radar Product {ry,rw,sf}, rw by default
    + radClass - radar Classification method {dwd,quartiles}, dwd by default - MUSS HERAUSGENOMMEN WERDEN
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
# 2 Animation of last timesteps [/animation]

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
# 3 Configuration [/config]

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
# 4 User documentation / Help [/help]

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