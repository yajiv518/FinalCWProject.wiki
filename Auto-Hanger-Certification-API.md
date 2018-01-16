# Auto Hanger Certification API

### AutoHanger Certification Insert/Update


**Request Url format:** PUT/api/stocks/{stockId}/certification/

**Request Url Sample:** PUT/api/stocks/1234/certification/


Send content type as text/JSON in the body of HTTP request

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
stockId| int | Unique Id of the stock i.e.CarTrade stock id. | Required. Greater than 0. Stock should be available at carwale.
certificationId | int | AutoHanger Certified(values from below table) | Optional. By default Cartrade certified(600)

Certification Type:

CertificationId | CertificationType
----------------- | -----
600 | Cartrade Certified
601 | AutoHanger Certified 

**Note:- In case of insert/update CarTrade certification, refer [this](https://github.com/sharmasahil1991/documentation/wiki/Stock-Certification-API-v3) for request body and validations.**

Request Body Sample for AutoHanger certification:
```json
{ 
  "certificationId":601
}
```

## Response

ResponseCode   |   Response
----------   |   --------    
200| Certification successfully updated for stock.
400| stock is not available at carwale
500| Internal Server Error

### AutoHanger Certification Delete
Method: DELETE/api/stocks/{stockId}/certification/

Send content type as text/JSON in the body of HTTP request

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
stockId| int | Unique Id of the stock i.e.CarTrade stock id. | Required. Greater than 0. Stock should be available at carwale.

## Response

ResponseCode   |   Response
----------   |   --------    
200| Certification successfully deleted.
400| Stock is not AutoHanger certified.
500| Internal Server Error
