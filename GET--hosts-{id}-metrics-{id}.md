Returns  metric requested by the id. 

### Resource URL
http://host_address/hosts/{id}/metrics/{id}

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
GET https://monitor_hostname/hosts/1/metrics/1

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


