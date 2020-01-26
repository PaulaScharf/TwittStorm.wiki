# Configuration Reference
Below is a reference of all keys available in the `config.yaml`.  

## `mongodb`  
Configuration for the mongodb.  
Must contain:
* `host` - adress of the host
* `port` - port number used
* `db_name` - name of the database
* `collection_name` - name of the collection  
  
### Example
```yaml
mongodb:
  host: localhost
  port: 27017
  db_name: itemdb
  collection_name: item
```
  
---
## `map`  
Default configuration for the map. Will be overwritten by parameters in the URL if present. 
Must contain:
* `center` - coordinates to the center of the map (first longitude than latitude)
* `zoom` - level of zoom
  
### Example
```yaml
map:
  center:
    - 10.5
    - 51.2
  zoom: 5
```
  
---
## `refresh_rate`  
Rate at which new weather events are requested from the server as milliseconds
  
### Example
```yaml
refresh_rate: 300000
```
  