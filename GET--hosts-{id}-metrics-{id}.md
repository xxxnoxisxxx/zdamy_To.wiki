Returns  metric requested by the id. 

### Resource URL
http://host_address/custom_parameters/{id}

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
GET https://monitor_hostname/hosts/{id}/metrics/{id}

### Example Response
```
{  
   "id":1,
   "metric_id":"1",
   "is_custom":"true",
   "type":"mean",
   "period":"5m"
}
```


