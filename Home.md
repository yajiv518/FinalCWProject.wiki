# Block Mobile-Numbers API

### Mobile-Number Insert

Method: PUT/api/blockmobile/

Send content type as text/JSON in the body of HTTP request. In header add key="source" and value="\<to be decide by CT team\>".

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
mobilenos| List\<string\> | List of mobile nos.(datatype of mobile no is string) to be blocked. | Required. Length>=1 and Length<=100
reason| string | reason for blocking. | Optional. Length<=250

```json
{ 
  "mobilenos":["9879879879","9654965496"],
  "reason":"Customer Complain"
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| Successfully Inserted.
400| "Message":"The request is invalid.","ModelState":{"mobilePanelInputs.mobilenos[x]":["Input string '123456df' is not a valid number. Path 'mobilenos[x]', line 2, position 68."],"mobilePanelInputs.MobileNos[x]":["mobile no is not in the correct format."],"mobilePanelInputs.MobileNos":["'Mobile Nos' should not be empty."],"mobilePanelInputs.MobileNos":["List should not contain more than 100 mobile nos."]}
500| Internal Server Error


### Mobile-Number Delete

Method: DELETE/api/blockmobile/

Send content type as text/JSON in the body of HTTP request. In header add key="source" and value="\<to be decide by CT team\>".

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
mobilenos| List\<string\> | List of mobile nos.(datatype of mobile no is string) to be blocked. | Required. Length>=1 and Length<=100
reason| string | reason for unblocking. | Optional. Length<=250

```json
{ 
  "mobilenos":["9879879879","9654965496"],
  "reason":"By mistake blocked"
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| Successfully Deleted.
400| "Message":"The request is invalid.","ModelState":{"mobilePanelInputs.mobilenos[x]":["Input string '123456df' is not a valid number. Path 'mobilenos[x]', line 2, position 68."],"mobilePanelInputs.MobileNos[x]":["mobile no is not in the correct format."],"mobilePanelInputs.MobileNos":["'Mobile Nos' should not be empty."],"mobilePanelInputs.MobileNos":["List should not contain more than 100 mobile nos."]}
500| Internal Server Error