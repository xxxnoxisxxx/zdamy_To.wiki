Edit existing custom parameter or add new.

### Resource URL
http://host_address/custom_parameters/

### Resource Information
* Response formats	**JSON**
* Requires authentication?	**Yes**

### Parameters
None

### Example Request
PUT https://monitor_hostname/custom_parameters

```
{
	"id": 1,
	"sensor_id": "1",
	"type": "mean",
        "period": "5m"
}
```

### Example Response
```
{
	"id": 1,
	"sensor_id": "1",
	"type": "mean",
        "period": "5m"
}
```


