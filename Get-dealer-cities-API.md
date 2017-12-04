# Get dealer cities API

### Get Cities

Method: GET/api/dealers/{dealerID}/cities/

API field description

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
dealerID| int| Dealer ID | Required. 

### Response


```json
[
    {
        "cityId": 1,
        "cityName": "Mumbai"
    },
    {
        "cityId": 2,
        "cityName": "Bangalore"
    },
    {
        "cityId": 3,
        "cityName": "Nagpur"
    },
    {
        "cityId": 4,
        "cityName": "Bhopal"
    }
]
```

ResponseCode   |   Response
----------   |   --------    
200| Successfully received dealer cities.
400| "Message":"The request is invalid.","ModelState":{"inputs.DealerId":["Dealer Id must be greater than 0."]}
401| Unauthorised 
403| dealer is not mapped. **OR** package has not been mapped. **OR** package has future date. **OR** dealer is not migrated. **OR** package has expired.
500| Internal Server Error

