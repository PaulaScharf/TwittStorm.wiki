# 0 Preface  
Version 0.1

### Base URL
Base URL of the Api is http://localhost:3000/api/internal

---
# 1 Database

## 1.1 Save items   

**Status**: Not specified / Prototype implemented  

**Request**: 
```  
POST db/add
{
   <attributes of the item>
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
*On Error*:  

show Error page


## 1.2 Read all items (with a query)

**Status**: Not specified / Prototype implemented  

**Request**: 
```  
POST db/get
{
   <attributes of the item>
}
```   

**Response**: 
*On Success*:  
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
*On Error*:  
show error page
  
**Example Request**: 
```  
POST db/get
{
   type: "Tweet"
}
``` 
## 1.3 Delete items

**Status**: Not specified / Prototype implemented  

**Request**: 
```
DELETE db/delete
{
   _id: <id of item>
}
```

**Response**: 
*On Success*:  
```
HTTP 1.1 200 OK
```  

*On Error*:  
show error page  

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
*On Error*:  

show Error page  

**Example Request**: 
 ```  
POST twitter/search
{
   q: "jesus",
   ...
}
``` 
---

# 2 Animation

## 2.1 Get previous

**Status**: Not specified / Prototype implemented  

**Request**: 
```  
POST animation/get
{
   <attribute for query>:<value>,
   ...
}
```  

**Response**:   
*On success*:  
```
HTTP 1.1 200 OK
...
```   
*On Error*:  

show Error page  

**Example Request**: 
 ```  
...
``` 
