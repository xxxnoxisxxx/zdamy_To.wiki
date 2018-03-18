Add new custom parameter.

### Resource URL
http://host_address/custom_parameters/

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
POST https://monitor_hostname/custom_parameters

```
{  
   "sensor_id":"1",
   "type":"mean",
   "period":"5m"
}
```

### Example Response
```
Formatted JSON Data
{  
   "id":1,
   "sensor_id":"1",
   "type":"mean",
   "period":"5m"
}
```


