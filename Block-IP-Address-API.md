# Block IP Addresses API

### IP Addresses Insert

Method: PUT/api/blockip/

Send content type as text/JSON in the body of HTTP request. In header add key="source" and value="\<to be decide by CT team\>".(length of value must be less than or equal to 30 character)

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
ipaddresses| List\<string\> | List of ip addresses to be blocked.(IPv4,IPv6,Combine IPv6 and IPv4) | Required. Length>=1 and Length<=20
reason| string | reason for blocking. | Optional. Length<=200

```json
{ 
  "ipaddresses":["172.16.2.214","2001:0db8:85a3:0000:0000:8a2e:0370:7334","::1234:5678:91.123.4.56"],
  "reason":"Customer Complain"
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| Successfully Inserted.
400| "Message":"The request is invalid.","ModelState":{"blockIpInputs.IpAddresses[x]":["172.16.sd2.214 is not correct IpAddress format."],"blockIpInputs.IpAddresses":["'Ip Addresses' should not be empty."],"blockIpInputs.IpAddresses":["List should not contain more than 20 ip addresses."],"Input":["Request body should not be null"]}
500| Internal Server Error


### Mobile-Number Delete

Method: DELETE/api/blockip/

Send content type as text/JSON in the body of HTTP request. In header add key="source" and value="\<to be decide by CT team\>".(length of value must be less than or equal to 30 character)

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
ipaddresses| List\<string\> | List of ip addresses to be unblocked.(IPv4,IPv6,Combine IPv6 and IPv4) | Required. Length>=1 and Length<=20
reason| string | reason for unblocking. | Optional. Length<=200

```json
{ 
  "ipaddresses":["172.16.2.214","2001:0db8:85a3:0000:0000:8a2e:0370:7334","::1234:5678:91.123.4.56"],
  "reason":"By mistake blocked"
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| Successfully Deleted.
400| "Message":"The request is invalid.","ModelState":{"blockIpInputs.IpAddresses[x]":["172.16.sd2.214 is not correct IpAddress format."],"blockIpInputs.IpAddresses":["'Ip Addresses' should not be empty."],"blockIpInputs.IpAddresses":["List should not contain more than 20 ip addresses."],"Input":["Request body should not be null"]}
500| Internal Server Error