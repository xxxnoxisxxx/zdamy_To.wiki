Returns the measurement specified by the id. 

### Resource URL
http://host_address/sensors/{id}/measurements/{id}

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
none

### Example Request
GET https://monitor_hostname/sensors/1/measurements/1

### Example Response
```
{  
   "id":1,
   "value":"10",
   "timestamp":"1521377614"
}
```


