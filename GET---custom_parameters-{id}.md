Returns custom parameter requested by the id. 

### Resource URL
http://host_address/custom_parameters/{id}

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
GET https://monitor_hostname/custom_parameters/1

### Example Response
```
{  
   "id":1,
   "sensor_id":"1",
   "type":"mean",
   "period":"5m"
}
```


