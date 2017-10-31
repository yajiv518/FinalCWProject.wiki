# Clear Verification status of Mobile Numbers API

### Delete Verified Mobile-Number  

Method: DELETE/api/verifiedmobile/

Send content type as text/JSON in the body of HTTP request. In header add key="source" and value="\<to be decide by CT team\>".(length of value must be less than or equal to 25 character).

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
mobilenos| List\<string\> | List of mobile nos.(datatype of mobile no is string) | Required. Length>=1 and Length<=100

```json
{ 
  "mobilenos":["9879879879","9654965496"]
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| Successfully changed the status of given Mobile Nos to 'Unverified'.
400| "Message":"The request is invalid.","ModelState":{"mobileUnverificationInputs.MobileNos[x]":["mobile no is not in the correct format."],"mobileUnverificationInputs.MobileNos":["'Mobile Nos' should not be empty."],"mobileUnverificationInputs.MobileNos":["List should not contain more than 100 mobile nos."],"Input":["mobileUnverificationInputs can not be null"]}
500| Internal Server Error
