Returns the last 20 measurements from a custom measurement unless requested otherwise. 

### Resource URL
http://host_address/custom_parameters /{id}/measurements

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
* count=number - specifies the maximum number of measurements that should be returned
* since=timestamp - specifies the timestamp since when the results will be returned

### Example Request
GET https://monitor_hostname/custom_parameters /1/measurements?count=100,since=1521377614

### Example Response
```
[  
   {  
      "id":1,
      "value":"10",
      "timestamp":"1521377614"
   },
   {  
      "id":2,
      "value":"11",
      "timestamp":"1521377615"
   }
]
```


