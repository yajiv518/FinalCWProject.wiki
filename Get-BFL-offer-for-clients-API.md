# Get BFL offer for clients API

Method: GET/api/customers/{mobile}/finance/

#### {mobile} validation

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
mobile| string | mobile number of user | mandatory, 10 digits, starts from 6/7/8/9.

## Response

ResponseCode   |   Response
----------   |   --------    
200| OK
400| Mobile no is invalid.
404| NotFound
500| Internal Server Error

#### Response Example(200 status code)

```json
{ 
    "LoanAmount": 100000,
    "LoanExpiry": "2017-11-30T18:19:12",
    "IsLoanClaimed": false
}
```