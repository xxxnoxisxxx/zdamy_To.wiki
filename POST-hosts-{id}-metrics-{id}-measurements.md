Add new measurement.

### Resource URL
http://host_address/hosts/{id}/metrics/{id}/measurements

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
POST https://monitor_hostname/hosts/{id}/metrics/{id}/measurements

```
 {  
      "value": 1,
      "timestamp":"2022-12-12T12:17:00Z"
 }
```

### Example Response
```
 {  
      "value": 1,
      "timestamp":"2022-12-12T12:17:00Z"
 }
```


