Returns all the sensors connected to the monitor. 

### Resource URL
http://host_address/sensors/

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
GET https://monitor_hostname/sensors

### Example Response
```
[  
   {  
      "id":1,
      "type":"CPU"
   },
   {  
      "id":2,
      "type":"MEMORY"
   }
]
```

