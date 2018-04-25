Add new metric.

### Resource URL
http://host_address/hosts/{id}/metrics

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
POST https://monitor_hostname/hosts/{id}/metrics

```
 {  
      "metric_id": 1,
      "type":"mean",
      "period_seconds":"300"
 }
```

### Example Response
```
 {  
      "id":1,
      "metric_id": 1,
      "is_custom":"true",
      "type":"mean",
      "period_seconds":"300"
 }
```


