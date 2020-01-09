# 0 Preface
 
This is the Permalink documentation for our TwittStorm - dynamic weather data system.  
This documentation consists of our four main pages:  
  
[1. Map](https://github.com/PaulaScharf/TwittStorm/wiki/Permalink#1-map-map)  
[2. Animation](https://github.com/PaulaScharf/TwittStorm/wiki/Permalink#2-animation-of-last-timesteps-animation)  
[3. Configuration](https://github.com/PaulaScharf/TwittStorm/wiki/Permalink#3-configuration-config)  
[4. User documentation](https://github.com/PaulaScharf/TwittStorm/wiki/Permalink#4-user-documentation--help-help)  

### Base URL  

The Base URL of the App is [http://localhost:3000](http://localhost:3000).
All other URLs in this document depend on this root URL and need to be added to the end of this base URL.

---
# 1 Map [/map]

**Request:**
```
GET /map?base={base}&mapZoom={mapZoom}&mapCenter={mapCenter}&wtype={?wtype}&radProd={radprod}&timestamp={timestamp}&aoi={aoi}
```

+ Parameters
    + base - type of basemap {}
    + mapZoom - zoom layer of map
    + mapCenter - center coordinates of map in format [long, lat]
    + wtype - type of weather to display {"radar", warnings ("unwetter")}
    + radProd - radar product {ry,rw,sf}, rw by default
    + timestamp - exact time for which data should be displayed - Epoch milliseconds
    + aoi - Area Of Interest for Tweet-Search

**Response:** HTTP 200 (text/html)
```

```

**Example Request:**
AKTUALISIEREN!
``` 
http://localhost:3000/map?base=streets&mapZoom=5&mapCenter=[10.5, 51.2]&wtype=unwetter

GET /map?base=streets&mapZoom=5&mapCenter=[10.5, 51.2]&wtype=unwetter
```   

**Example Response:** HTTP 200 (text/html)
``` 
<!-- Project: TwittStorm, Geosoftware 2, WiSe 2019/2020 -->
<!-- Authors: Jonathan Bahlmann, Katharina Poppinga, Benjamin Rieke, Paula Scharf -->

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1" />

  <title>TwittStorm</title>
  <link rel="stylesheet" type="text/css" href="/css/project.css">
  <link rel="stylesheet" href="/bootstrap/css/bootstrap.min.css">
  <link rel="stylesheet" href="/mapbox/mapbox-gl.css"/>
  <link rel="stylesheet" href="/mapbox-draw/mapbox-gl-draw.css"/>
  <link rel="stylesheet" href="/leaflet/leaflet.css"/>
</head>

<body onload = "showMap()">

  <!-- navbar -->
  <!-- Project: TwittStorm, Geosoftware 2, WiSe 2019/2020 -->
<!-- Authors: Jonathan Bahlmann, Katharina Poppinga, Benjamin Rieke, Paula Scharf -->

<nav class="navbar navbar-expand-lg navbar-light bg-light">
    <a class="navbar-brand  active" href="/">TwittStorm</a>
    <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNavAltMarkup" aria-controls="navbarNavAltMarkup" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNavAltMarkup">
        <div class="navbar-nav">
            <a class="nav-item nav-link  active" href="/">Map</a>
            <a class="nav-item nav-link " href="/animation">Animation</a>
            <a class="nav-item nav-link " href="/configuration">Configuration</a>
            <a class="nav-item nav-link " href="/help">Help</a>
        </div>
    </div>
</nav>


  <main>

    <!-- status display -->
    <div class="loading" id="loading" style="display:none">
      <div class="information" id="information">
        <p></p>
      </div>
    </div>

    <!-- map -->
    <div class="container-fluid">
      <div id="map">
        <!-- DWD selection menu -->
        <div id="menu" style="display:none"></div>



        <!-- Product selection menu -->
        <div id="productMenu" style="display:none">
          <a href="#" id="raster" class="selector" onclick="openMenu(this, rasterMenu)" title="Request radar data">Radar</a>
          <a href="#" id="severeWeather" class="active" onclick="openMenu(this, menu); loadSevereWeather();" title="Request severe weather data">Severe Weather</a>
        </div>

        <!-- Raster selection menu -->
        <!-- Add functions for raster display here -->
        <div id="rasterMenu" class="inputGroup" style="display:none">
          <div>
            <input id="radio1" name="radio" type="radio" onclick="loadRaster('ry');"> 5 Minutes</input>
          </div>
          <div>
            <input id="radio2" name="radio" type="radio" onclick="loadRaster('rw');"> 60 Minutes</input>
          </div>
          <div>
            <input id="radio3" name="radio" type="radio" onclick="loadRaster('sf');"> 24 Hours</input>
          </div>
        </div>

        <!-- button to open up the menu. image taken from https://freeicons.io/user-interface-and-electronics/layer-up-down-screen-multiple-interface-ui-d-cd-icon-892 -->
        <nav id="menuButton" class="button" onclick="openMenu(this, productMenu);" title="Change Layers">
          <div id="buttonIcon">
            <img src="/css/Layer-Icon.png"/>
          </div>
        </nav>

        <!-- button to show and hide the boundaries of germany. image taken from https://upload.wikimedia.org/wikipedia/commons/e/e3/Karte_Deutschland.svg -->
        <!-- Alternative: Change img src to /css/Germany-Outline.svg. image taken from: https://upload.wikimedia.org/wikipedia/commons/f/f2/Germany-Outline.svg-->
        <nav id="germanyButton" class="container" onclick="removeAddGermany();" title="Toggle Germany Boundaries" style="display:none">
          <div id="germanyIcon">
            <img src="/css/Karte_Deutschland.svg" width="20" height="20"/>
          </div>
        </nav>

        <!-- map-legend -->
        <div class="map-overlay top">
          <div class="map-overlay-inner">
            <div id="legend" class="legend">
            </div>
            <div id="metadata">
              <br>
              <p id="dataSource"></p>
              <p id="dataTimestamp"></p>
              <p id="timestampLastRequest"></p>
              <p id="refreshRate"></p>
              <p id="posAccuracy"></p>
            </div>
          </div>
        </div>

        <!-- Style Selector -->
        <div class="switch-field" id='styleMenu'>
          <input id='navigation-guidance-day-v4' type='radio' name='switch-two' value='streets' onchange="updateURL('base', 'streets')" checked='checked'>
          <label for='navigation-guidance-day-v4'>Streets</label>
          <br>
          <input id='satellite-v9' type='radio' name='switch-two' value='satellite' onchange="updateURL('base', 'satellite')">
          <label for='satellite-v9'>Satellite</label>
        </div>

        <!-- Pan Buttons -->
        <!-- image taken from https://freeicons.io/user-interface-and-electronics/arrow-backword-back-ui-left-interface-e-da-c-a-icon-811 -->
        <nav id="panButtonL" class="button" onclick="panMapWithButton('left');" title="Pan map to the left">
          <div id="panButton_L_img" class="panButtonImg">
            <img src="/css/pan.png"/>
          </div>
        </nav>
        <nav id="panButtonR" class="button" onclick="panMapWithButton('right');" title="Pan map to the right">
          <div id="panButton_R_img" class="panButtonImg">
            <img src="/css/pan.png"/>
          </div>
        </nav>
        <nav id="panButtonU" class="button" onclick="panMapWithButton('up');" title="Pan map up">
          <div id="panButton_U_img" class="panButtonImg">
            <img src="/css/pan.png"/>
          </div>
        </nav>
        <nav id="panButtonD" class="button" onclick="panMapWithButton('down');" title="Pan map down">
          <div id="panButton_D_img" class="panButtonImg">
            <img src="/css/pan.png"/>
          </div>
        </nav>
      </div>


    </main>

    <!-- footer -->
    <!-- Project: TwittStorm, Geosoftware 2, WiSe 2019/2020 -->
<!-- Authors: Jonathan Bahlmann, Katharina Poppinga, Benjamin Rieke, Paula Scharf -->

<footer class="page-footer font-small">
    <div align="center">
        <a href="/author">Author Contacts</a>
        <p class="footertext">© 2020</p>
    </div>
</footer>


  </body>
  </html>
  <script src="/jquery/jquery.js"></script>
  <script src="/popper/umd/popper.js"></script>
  <script src="/bootstrap/js/bootstrap.js"></script>
  <script src="/mapbox/mapbox-gl.js"></script>
  <script src="/mapbox-draw/mapbox-gl-draw.js"></script>
  <script src="/leaflet/leaflet.js"></script>
  <script src="/turf/turf/turf.min.js"></script>
  <script src="/jsnlog/jsnlog.min.js"></script>

  <script>
    var paramArray = {"wtype":"unwetter","base":"streets","mapZoom":"5","mapCenter":"[10.5, 51.2]","config":{"data_path":"~/data","mongodb":{"host":"localhost","port":27017,"db_name":"itemdb","collection_name":"item"},"current_time":null,"map":{"center":[10.5,51.2],"zoom":5},"refresh_rate":300000,"timestamp_last_warnings_request":1578608863261,"max_age_tweets":null,"keys":{"twitter":{"consumer_key":"MrvR3iGRtOYWEHvyX1GQvbgbn","consumer_secret":"8fDd8OEVcklCC4a0JdWa5P7dOC3J3p029jhFSITbwmDwnVN8CA","access_token_key":"1186999137541283840-8t6BUIDVX9it9aZznjRX7QmIduO4dw","access_token_secret":"W9b9MvmH93UTbiTcEMr1h2IBqLc2lQfF3LtqphfdeReJK"},"mapbox":{"access_key":"pk.eyJ1Ijoib3VhZ2Fkb3Vnb3UiLCJhIjoiY2pvZTNodGRzMnY4cTNxbmx2eXF6czExcCJ9.pqbCaR8fTaR9q1dipdthAA"}},"dwd":{"warnings":"https://maps.dwd.de/geoserver/dwd/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=dwd%3AWarnungen_Gemeinden_vereinigt&maxFeatures=200&outputFormat=application%2Fjson","radar":"ftp://ftp-cdc.dwd.de/weather/radar/radolan/"}}};
  </script>

  <script src="/javascripts/urlNaming.js"></script>
  <script src="/javascripts/germanyBoundary.js"></script>
  <script src="/javascripts/mapInteraction.js"></script>
  <script src="/javascripts/mapboxDraw.js"></script>
  <script src="/javascripts/mapbox.js"></script>
``` 

---
# 2 Animation of last timesteps [/animation]

**Request:**
```
GET /animation?base={base}&mapZoom={mapZoom}&mapCenter={mapCenter}&wtype={?wtype}&radProd={radprod}
```

+ Parameters
    + base - type of basemap {}
    + mapZoom - zoom layer of map
    + mapCenter - center coordinates of map in format [long, lat]
    + wtype - type of weather to display {"radar", warnings ("unwetter")}
    + radProd - radar product {ry,rw,sf}, rw by default

**Response:** 200 (text/html)

```
HTTP 200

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

**Response:** 200 (text/html)

```
HTTP 200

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

**Response:** 200 (text/html)

```
HTTP 200

```
**Example Request:**
``` 
``` 

**Example Response:**
``` 
``` 