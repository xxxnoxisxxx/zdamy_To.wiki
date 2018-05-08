Returns all the hosts connected to the monitor. 

### Resource URL
http://host_address/hosts/

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
* namepattern=string - all hosts containing this string in name will be returned

### Example Request
GET https://monitor_hostname/hosts

### Example Response
```
[  
   {  
      "id": 1
      "ip":"192.168.0.1"
      "mac": "00:0A:E6:3E:FD:E1"
      "name": "host1"
      "cpu":"Intel Core i3 7300"
      "memory": "8G"
      
   },
   {  
      "id": 2
      "ip":"192.168.0.2"
      "mac": "00:0A:E6:3E:FD:E2"
      "name": "host2"
      "cpu":"Intel Core i3 7300"
      "memory": "32G"
      
   }
]
```

