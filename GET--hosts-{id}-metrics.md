Returns the list of all metrics for a host. 

### Resource URL
http://host_address/hosts/{id}/metrics

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
* is_custom=true/false - only return custom or non-custom metrics

### Example Request
GET https://monitor_hostname/hosts/1/metrics

### Example Response
```
[  
   {  
      "id":1,
      "is_custom":"true",
      "type":"mean",
      "period":"5m"
   },
   {  
      "id":2,
      "is_custom":"false",
      "type":"CPU"
   }
]
```


