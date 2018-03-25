Add new custom metric. Attempting to edit a parameter that is non custom will result with client error.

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
      "id":1,
      "is_custom":"true",
      "type":"mean",
      "period":"5m"
 }
```

### Example Response
```
 {  
      "id":1,
      "is_custom":"true",
      "type":"mean",
      "period":"5m"
 }
```


