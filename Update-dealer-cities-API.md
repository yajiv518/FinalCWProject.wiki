# Update dealer cities API

### Insert/Replace Cities

Method: PUT/api/dealers/{dealerID}/cities/

Send content type as text/JSON in the body of HTTP request.

API field description

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
cityids| List\<int\>| List of city ids. | Required. Length<=50

```json
{ 
  "cityids":[1,2,3,4,5]
}
```
### Response

ResponseCode   |   Response
----------   |   --------    
200| Successfully updated dealer cities.
400| "Message":"The request is invalid.","ModelState":{"inputs.DealerId":["Dealer Id must be greater than 0."],"inputs.CityIds":["'City Ids' should not be empty."],"inputs.CityIds":["City Ids should not contain more then 50 cityids."],"Input":["Request body should not be null"]}
401| Unauthorised 
403| dealer is not mapped. **OR** package has not been mapped. **OR** package has future date. **OR** dealer is not migrated. **OR** package has expired.
500| Internal Server Error

### Delete Dealer Cities

Method: DELETE/api/dealers/{dealerID}/cities/

Send content type as text/JSON in the body of HTTP request.

### Response

ResponseCode   |   Response
----------   |   --------    
200| Successfully deleted dealer cities.
400| "Message":"The request is invalid.","ModelState":{"inputs.DealerId":["Dealer Id must be greater than 0."]}
401| Unauthorised 
500| Internal Server Error