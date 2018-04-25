Edit existing custom parameter or add new. Attempting to edit a parameter that is non custom will result with client error.

### Resource URL
http://host_address/hosts/{id}/metrics/

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
PUT https://monitor_hostname/hosts/{id}/metrics/

```
{  
      "id":1,
      "metric_id": 2,
      "type":"mean",
      "period_seconds":"300"
}
```

### Example Response
```
{  
      "id":1,
      "metric_id": 2,
      "is_custom":"true",
      "type":"mean",
      "period_seconds":"300"
}
```


