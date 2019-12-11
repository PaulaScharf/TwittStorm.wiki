# 0 Preface  
Version 0.1

### Base URL
Base URL of the API is http://localhost:3000/api/internal

---
# 1 Database

## 1.1 Save items   

**Status**: specified / implemented  

**Request**: 
```  
POST db/add
{
   [
      {
         <attributes of an item>
      },
      {
         <attributes of another item>
      },
      ...
   ]
}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{  
    error: 0,  
    msg: "item with the ID " + <id of item> + " is saved."  
}  
```   
*On error*:  
show error-page

**Example Request**: 
```  
POST db/add
{
   [
      {
         name: "Pete"
      }
   ]
}
``` 

## 1.2 Read items (with a query)

**Status**: specified / implemented  

**Request**: 
```  
POST db/get
{
   <attribute for query>:<value>,
   ...
}
```   

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
   {
       <item 1>
   },
   ...
   {
        <item n>
   }
}
```  
*On error*:  
show error-page
  
**Example Request**: 
```  
POST db/get
{
   type: "Tweet"
}
``` 
## 1.3 Delete items

**Status**: specified / implemented  

**Request**: 
```
DELETE db/delete
{
   <attribute for query>:<value>,
   ...
   <operator>:<condition>,
   ...
}
```

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
```  

*On error*:  
show error-page  

**Example Request**: 
```  
DELETE db/delete
{
   _id:"1234"
}
``` 
## 1.4 Update items

**Status**: specified / implemented  

**Request**: 
```
PUT db/update
{
   query: 
   {
       <attribute for query>:<value>,
       ...
       <operator>:<condition>,
       ...
   },
   update: 
   {
       <attribute which is to be updated>:<new value>,
       ... 
       <operator>:<condition>,
       ...
   }
}
```

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
```  

*On error*:  
show error-page  

**Example Request**: 
```  
PUT db/update
{
   query:
      {
        _id: _id
      },
    update:
      {
        "$push": '{"timestamps": 1234}'
      }
}
```
---
# 2 Twitter

## 2.1 Search API   

**Status**: Not specified / Prototype implemented  

**Request**: 
```  
POST twitter/search
{
   <attribute for query>:<value>,
   ...
}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{  
    "statuses": [
        {
            "created_at": "Tue Nov 05 13:20:47 +0000 2019",
            "id": 1191706927539064835,
            ...
        },
        ...
    ]
}  
```   
*On error*:  
show Error-page  

**Example Request**: 
 ```  
POST twitter/search
{
   q: "jesus",
   ...
}
``` 
---
# 3 Precipitation radar (DWD)

## 3.1 GET raster polygons

**Status**: Not specified / Prototype implemented  

**Request**: 
```  
GET /raster/{radarProduct}/{classification}
```  
+ Parameters
    + radarProduct (string) short radar product code; see documentation: https://www.dwd.de/DE/leistungen/radolan/produktuebersicht/radolan_produktuebersicht_pdf.pdf?__blob=publicationFile&v=7
        + 'sf' sum of / every 24 hours
        + 'rw' sum of / every 60 minutes
        + 'ry' sum of / every 5 minutes
    + classification (string) classification method
        + 'quartiles': statistical [min - 25%, 25%-median, median - 75%, 75% - max]
        + 'dwd': using dwd definition of classes: https://www.dwd.de/DE/service/lexikon/Functions/glossar.html?lv2=101812&lv3=101906


**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
{
    "type": "PrecipitationRadar",
    "rasterMeta": ...,
    "classBorders": ...,
    "geometry": {
        "type": "FeatureCollection",
        "features": [
            {
                "type": "Feature",
                "properties": {
                "class": object.class
                },
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                    ...
                    ]
                }
            },
            {
                "type": "Feature",
                "properties": {
                "class": object.class
                },
                "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                    ...
                    ]
                }
            } 
        ]
    }
}  
```   
*On error*:  
show Error-page  

**Example Request**: 
 ```  
GET /raster/rw/quantiles
``` 
