Add new host.

### Resource URL
http://host_address/hosts/

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
POST https://monitor_hostname/hosts/

```
{  
      "ip":"192.168.0.1"
      "mac": "00:0A:E6:3E:FD:E1"
      "name": "host1"
      "cpu":"Intel Core i3 7300"
      "memory": "8G"
      
}
```

### Example Response
```
{  
      "id": 1
      "ip":"192.168.0.1"
      "mac": "00:0A:E6:3E:FD:E1"
      "name": "host1"
      "cpu":"Intel Core i3 7300"
      "memory": "8G"
      
}
```


