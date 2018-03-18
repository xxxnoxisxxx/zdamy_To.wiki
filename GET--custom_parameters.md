Returns the list of all defined custom parameters. 

### Resource URL
http://host_address/custom_parameters/

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
* sensor=sensor_id - specifies the sensor for which the custom measurements should be returned

### Example Request
GET https://monitor_hostname/custom_parameters?sensor=1

### Example Response
```
Formatted JSON Data
[  
   {  
      "id":1,
      "sensor_id":"1",
      "type":"mean",
      "period":"5m"
   },
   {  
      "id":1,
      "sensor_id":"1",
      "type":"mean",
      "period":"1m"
   }
]
```


