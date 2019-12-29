# 0 Preface  
Version 0.1

This is the API documentation for our TwittStorm - dynamic weather data system.  
This documentation consists of our three main data parts:  
  
[1. severe weather warning events from the DWD](https://github.com/PaulaScharf/TwittStorm/wiki/API#1-severe-weather-warnings-dwd)  
[2. precipitation radar data from the DWD](https://github.com/PaulaScharf/TwittStorm/wiki/API#2-precipitation-radar-dwd)  
[3. social media data from Twitter](https://github.com/PaulaScharf/TwittStorm/wiki/API#3-tweets)  
[4. animation](https://github.com/PaulaScharf/TwittStorm/wiki/API#4-animation)  
[5. configuration](https://github.com/PaulaScharf/TwittStorm/wiki/API#5-config)  

### Base URL  
The Base URL of the API is http://localhost:3000/api/ [...]
All other URLs in this document depend on this root URL and need to be added to the end of this base URL ([...]).

---
# 1 Severe weather warnings (DWD)

This endpoint returns severe weather warning data from the DWD on local authority level in JSON format.

## 1.1 GET severe weather warnings

**Status**: Not specified / Prototype implemented  

**Request**:
```  
GET /warnings/{timestamp}
```  
+ Parameters
    + timestamp (int) - a timestamp in Epoch milliseconds

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
  "type": "SevereWeatherWarnings",
  "events": {
    [
      {
        "_id": <id>,
        "type": "Unwetter",
        "dwd_id": <dwd_id>,
        "timestamps": [<timestamp>, <timestamp>, ...],
        "geometry": <geoJSON>,
        "properties": {
          <event>: <value>,
          <ec_ii>: <value>,
          ...
          <onset>: <timestamp>,
          <effective>: <timestamp>,
          <expires>: <timestamp>
          }
      },
      ...
    ]
  }
}
```   
*On error*:
- in case the reqest attributes contain errors
```  
 HTTP 1.1 422
{  
  err_msg: <error message:string>
}
```  
- in case of a server error
```  
 HTTP 1.1 500
{  
  err_msg: <error message:string>
}
``` 
- in case of not found
```  
 HTTP 1.1 404 Not Found
<!-- Project: TwittStorm, Geosoftware 2, WiSe 2019/2020 -->
<!-- Authors: Jonathan Bahlmann, Katharina Poppinga, Benjamin Rieke, Paula Scharf -->

<h1>Not Found</h1>
<h2>404</h2>
<pre>NotFoundError: Not Found
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\app.js:198:8
    at Layer.handle [as handle_request] (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\layer.js:95:5)
    at trim_prefix (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:317:13)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:284:7
    at Function.process_params (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:335:12)
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:275:10)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:635:15
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:260:14)
    at Function.handle (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:174:3)
    at router (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:47:12)</pre>

```  

**Example Request**:
 ```  
GET /warnings/1576582478501 
```
**Example Response**:
```  
HTTP 1.1 200 OK
{
  ...
}
``` 
---
# 2 Precipitation radar (DWD)

This endpoint returns precipitation radar data from the DWD in JSON format containing i.a. classified polygons.

## 2.1 GET precipitation data

**Status**: Prototype implemented  

**Request**:
```  
GET /radar/{radarProduct}/{classification}
```  
+ Parameters
    + radarProduct (String) - short radar product code;  
      see documentation: https://www.dwd.de/DE/leistungen/radolan/produktuebersicht/radolan_produktuebersicht_pdf.pdf?__blob=publicationFile&v=7
        + 'ry'&nbsp;&nbsp;sum of / every &nbsp;5 minutes
        + 'rw'&nbsp;sum of / every 60 minutes
        + 'sf'&nbsp;&nbsp;sum of / every 24 hours
    + classification (String) - classification method
        + 'quartiles':&nbsp;&nbsp;statistical [min - 25%, 25% - median, median - 75%, 75% - max]
        + 'dwd':&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;using DWD definition of classes: https://www.dwd.de/DE/service/lexikon/Functions/glossar.html?lv2=101812&lv3=101906


**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
   "type":"RainRadar",
   "rasterMeta": {
   "filename":"/tmp/Rtmpb9KWdz/raa01-sf_10000-1912171050-dwd---bin",
   "date":"2019-12-17 10:50:00",
   "product":"SF",
   "location":"10000",
   "id_vs":"VS",
   "radolan_version":"2.21.0",
   "precision":0.1,
   "interval_minutes":1440,
   "dim":[900,900],
   "radius_format":"3",
   "radars": [
"asb","boo","ros","hnr","umd","pro","ess","fld","drs","neu","nhb","oft","eis","tur","isn","fbg","mem"
                  ],
"radarn": ["asb 24","boo 22","drs 24","eis 24","ess 24","fbg 24","fld 24","hnr 24","isn 24","mem 24","neu 24","nhb 24","oft 24","pro 24","ros 24","tur 24","umd 24"
               ]
                       },
"classBorders": {
"classes": [
                   [0,6,1],
                   [6,24,2],
                   [24,120,3],
                   [120,10000,4]
                ]
                         },
"geometry": {
"type":"FeatureCollection",
"features": [
                       {
"type":"Feature",
"properties":{"class":2},
"geometry":{
"type":"Polygon",
"coordinates":[[[11.8363,54.8797],[11.8635,54.8797],[11.8635,54.8711],[11.8363,54.8711],[11.8363,54.8797]]]}},
{
"type":"Feature",
"properties":{"class":2},
"geometry":{
"type":"Polygon",
"coordinates":[[[10.7075,54.6657],[10.7211,54.6657],[10.7211,54.6571],[10.7075,54.6571],[10.7075,54.6657]]]}},
```

*On error*:
- in case the reqest attributes contain errors
```  
 HTTP 1.1 422
{  
  err_msg: <error message:string>
}
```  
- in case of a server error
```  
 HTTP 1.1 500
{  
  err_msg: <error message:string>
}
``` 
- in case of not found
```  
 HTTP 1.1 404 Not Found
<!-- Project: TwittStorm, Geosoftware 2, WiSe 2019/2020 -->
<!-- Authors: Jonathan Bahlmann, Katharina Poppinga, Benjamin Rieke, Paula Scharf -->

<h1>Not Found</h1>
<h2>404</h2>
<pre>NotFoundError: Not Found
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\app.js:198:8
    at Layer.handle [as handle_request] (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\layer.js:95:5)
    at trim_prefix (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:317:13)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:284:7
    at Function.process_params (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:335:12)
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:275:10)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:635:15
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:260:14)
    at Function.handle (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:174:3)
    at router (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:47:12)</pre>

```  

**Example Request**:
```  
GET /radar/rw/dwd
```
**Example Response**:
```  
HTTP 1.1 200 OK
{
  ...
}
```

---
# 3 Tweets

## 3.1 POST to get tweets 

This endpoint searches for tweets for a specified polygon at a given time for a certain type of weather (e.g. ‘snowfall’ or ‘heavy rain’).

**Status**: Not specified / Prototype implemented  

**Request**:  
```  
POST /twitter/tweets
{
  twitterSearchQuery: {
    geometry: <geoJson>
    searchWords: [<searchWord>, <searchWord>,...]
  },
  dwd_id: <value>,
  currentTimestamp: <value>
}
```  
Note: _Even though this is a POST method, it is getting tweets as a response._

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{  
  "statuses": [
    {
      "created_at": "Tue Nov 05 13:20:47 +0000 2019",
      "id": 1191706927539064835,
      "dwd_id": 
    },
    ...
  ]
}  
```
  
*On error*:
- in case the reqest attributes contain errors
```  
 HTTP 1.1 422
{  
  err_msg: <error message:string>
}
```  
- in case of a server error
```  
 HTTP 1.1 500
{  
  err_msg: <error message:string>
}
``` 
- in case of not found
```  
 HTTP 1.1 404 Not Found
<!-- Project: TwittStorm, Geosoftware 2, WiSe 2019/2020 -->
<!-- Authors: Jonathan Bahlmann, Katharina Poppinga, Benjamin Rieke, Paula Scharf -->

<h1>Not Found</h1>
<h2>404</h2>
<pre>NotFoundError: Not Found
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\app.js:198:8
    at Layer.handle [as handle_request] (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\layer.js:95:5)
    at trim_prefix (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:317:13)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:284:7
    at Function.process_params (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:335:12)
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:275:10)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:635:15
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:260:14)
    at Function.handle (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:174:3)
    at router (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:47:12)</pre>

```  

**Example Request**:
```  
POST twitter/tweets
{
  ...
}
```

**Example Response**:
 ```  
HTTP 1.1 200 OK
{  
  "statuses": [
    {
      "created_at": "Tue Nov 05 13:20:47 +0000 2019",
      "id": 1191706927539064835,
      "dwd_id": 
    },
    ...
  ]
}  
```

## 3.2 DELETE tweet

This endpoint deletes an individual tweet.

**Status**: Not specified / not implemented  

**Request**:

```  
DELETE /twitter/tweet
{
  id: <id>
}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
```   
*On error*:
- in case the reqest attributes contain errors
```  
 HTTP 1.1 422
{  
  err_msg: <error message:string>
}
```  
- in case of a server error
```  
 HTTP 1.1 500
{  
  err_msg: <error message:string>
}
``` 
- in case of not found
```  
 HTTP 1.1 404 Not Found
<!-- Project: TwittStorm, Geosoftware 2, WiSe 2019/2020 -->
<!-- Authors: Jonathan Bahlmann, Katharina Poppinga, Benjamin Rieke, Paula Scharf -->

<h1>Not Found</h1>
<h2>404</h2>
<pre>NotFoundError: Not Found
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\app.js:198:8
    at Layer.handle [as handle_request] (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\layer.js:95:5)
    at trim_prefix (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:317:13)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:284:7
    at Function.process_params (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:335:12)
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:275:10)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:635:15
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:260:14)
    at Function.handle (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:174:3)
    at router (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:47:12)</pre>

```  

**Example Request**:
 ```  
DELETE twitter/tweet
{
  id: 1234
}
```
**Example Response**:
```
HTTP 1.1 200 OK
```
---
# 4 Animation

This endpoint retrieves past weather information. It will retrieve weather info for up to 10 old timestamps that are at most 50 minutes old.
## 4.1 GET previousWeather

**Status**: Not specified / Prototype implemented  

**Request**:
```  
GET /previousWeather/{wType}/{currentTimestamp}
```  
+ Parameters
   + wType (String) - weather type (either "SevereWeatherWarnings" or "rainRadar")
   + currentTimestamp (number) - current time as epoch timestamp

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
   "type": "SevereWeatherWarnings" || "rainRadar",
   <timestamp 1>: [
       {
            "_id": <id>,
            "type": "Unwetter" || "Radar",
            ...
       },
       {
            "_id": <id>,
            "type": "Unwetter" || "Radar",
            ...
       },
       ...
   ],
   ...
   <timestamp 10>: [
       {
            "_id": <id>,
            "type": "Unwetter" || "Radar",
            ...
       },
       {
            "_id": <id>,
            "type": "Unwetter" || "Radar",
            ...
       },
       ...
   ]
}
```   
*On error*:
- in case the reqest attributes contain errors
```  
 HTTP 1.1 422
{  
  err_msg: <error message:string>
}
```  
- in case of a server error
```  
 HTTP 1.1 500
{  
  err_msg: <error message:string>
}
``` 
- in case of not found
```  
 HTTP 1.1 404 Not Found
<!-- Project: TwittStorm, Geosoftware 2, WiSe 2019/2020 -->
<!-- Authors: Jonathan Bahlmann, Katharina Poppinga, Benjamin Rieke, Paula Scharf -->

<h1>Not Found</h1>
<h2>404</h2>
<pre>NotFoundError: Not Found
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\app.js:198:8
    at Layer.handle [as handle_request] (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\layer.js:95:5)
    at trim_prefix (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:317:13)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:284:7
    at Function.process_params (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:335:12)
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:275:10)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:635:15
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:260:14)
    at Function.handle (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:174:3)
    at router (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:47:12)</pre>

```  
**Example Request**:
 ```  
GET /previousWeather/rainRadar/1576847372
```
---

# 5 Config

This endpoint updates the config

## 5.1 POST config

**Status**: Not specified / Prototype implemented  

**Request**:
```  
POST /config/
{
   "map.center": <array with two elements (x and y extent)>,
   "map.zoom": <zoomlevel>,
   "max_age_tweets": <milliseconds>,
   "current_time": <epoch timestamp>
}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
  "msg": "success"
}
```   
*On error*:
- in case the reqest attributes contain errors
```  
 HTTP 1.1 422
{  
  err_msg: <error message:string>
}
```  
- in case of a server error
```  
 HTTP 1.1 500
{  
  err_msg: <error message:string>
}
``` 
- in case of not found
```  
 HTTP 1.1 404 Not Found
<!-- Project: TwittStorm, Geosoftware 2, WiSe 2019/2020 -->
<!-- Authors: Jonathan Bahlmann, Katharina Poppinga, Benjamin Rieke, Paula Scharf -->

<h1>Not Found</h1>
<h2>404</h2>
<pre>NotFoundError: Not Found
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\app.js:198:8
    at Layer.handle [as handle_request] (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\layer.js:95:5)
    at trim_prefix (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:317:13)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:284:7
    at Function.process_params (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:335:12)
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:275:10)
    at C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:635:15
    at next (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:260:14)
    at Function.handle (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:174:3)
    at router (C:\Users\paula\OneDrive\Dokumente\NotFun\Studium\5. Semester\Geosoftware 2\TwittStorm\node_modules\express\lib\router\index.js:47:12)</pre>

```  
**Example Request**:
 ```  
POST /config/
{
  "current_time": 500000
}
```
note:
If you put in different attributes than the ones specified (map.zoom, max_age_tweets,...), they will be ignored.