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
POST /add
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
POST /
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

## 1.3 Delete items

**Status**: Not specified / Prototype implemented  

**Request**: 
```
DELETE /delete
{
   _id: <id of item>
}
```

**Response**: 
*On Success*:  
```
HTTP 1.1 200 OK
```

---
# 2 Twitter