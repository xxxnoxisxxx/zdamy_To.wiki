Returns all the sensors connected to the monitor. 

### Resource URL
http://host_address/hosts/

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
GET https://monitor_hostname/hosts

### Example Response
```
[  
   {  
      "id":1,
      "ip":"192.168.0.1"
   },
   {  
      "id":2,
      "ip":"192.168.0.2"
   }
]
```

