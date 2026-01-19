# 1 Getting Started
## 1.1 Fundamentals of Rest APIs

Object Service provides a REST interface for performing CRUD operations on different categories of data stored in 
GS, including business data, audit data, as-of data, meta-data, raw data, and schema. Moreover, it enables the 
initiation of business process flow events, which in turn activate workflows internally.

The following REST API services are supported by this Service APIs::
Object Metadata
Publishing
Inbound
Tracing
Orchestrator Rest API
Operations
Audit

## 1.2 REST API Objects

It is a structured representation of financial entities like Equity, Issuer, and Market, built using a set of logically structured Object fields. Objects are used within the framework to provide an abstraction layer for data processing, aiming to maintain consistency and reusability across various components of the system.
Specific metadata APIs are provided for getting more details regarding existing Objects, following is a quick list of metadata APIs:

* Get List of Objects- This API provides a complete list of Objects names.
* Get List of Fields for Objects- This API provides a list of fully qualified paths for all fields for a given Objects.
* Get Schema Definition for Objects- This API provides JSON/XML schema definition for the given Objects.
* Get Type of Field - This API provides details about the data type for a given field.
* Get List of Fields for Template - This API provides a list of fully qualified paths for all fields in a given template.
* Get Default Value - This API provides default values for a given field.

APIs operate on Objects, so it is advisable to have a clear understanding of which Objects should be utilized for accessing different APIs. The fields that are part of the Objects define:

* Filtering criteria (EQL)
* Response schema
* Performance of API
* Pagination parameters such as limit

## 1.3 Pagination

When processing a large dataset, the APIs automatically paginate the response based on the limit parameter. The HTTP response code can be referenced to determine if the received response is partial or complete. The following is a list of success response code:

1. 200 - complete response received successfully
2. 206 - partial response received successfully
3. 204 - no data found, api executed successfully

Pagination link information is included in the response, along with the response headers, when APIs return a 206 HTTP response code. The following links are made available:

* First
* Next
* Previous
* Last

# 2 Authentication

## 2.1 Token Generation

It is integrated with Keycloak to establish security measures for API access. The Access Token generation API is included as part of the API Definition. The following are the specific details of the token API:

EndPoint: /openid-connect/token/

To generate a token, fill in the required parameters as follows:

| Name     | Data Type | Description | Required |
|----------|-----------|-------------|----------|
| username |  String   |   'user'    |Y         |
| password |  String   | Provide Paasword   |Y  |
| client_secret |  String   | 'client secret'   |Y  |
| client_id |  String   | ObjectService   |Y  |

For example, if you provide the above input values in a request for each API parameter, the API will provide a response as shown in the following screenshot:

<img width="837" height="548" alt="RESTAPI01" src="https://github.com/user-attachments/assets/f7a12d9c-0071-42c0-a511-9b9312a75294" />

**Request**

`const qs = require("querystring");`
`const http = require("https");`
`const options = {`
`"method": "POST",`
`"hostname": "repo.com",`
`"port": "9343",`
`"path": "/auth/realms/edm/protocol/openid-connect/token/",`
`"headers": {`
`"Content-Type": "application/x-www-form-urlencoded",`
`"Authorization": "token"`
  `}`
`};`
`const req = http.request(options, function (res) {`
`const chunks = [];`
  `res.on("data", function (chunk) {`
    `chunks.push(chunk);`
  `});`
  `res.on("end", function () {`
`const body = Buffer.concat(chunks);`
    `console.log(body.toString());`
  `});`
`});`
`req.write(qs.stringify({`
  `password: 'user1@123',`
  `grant_type: 'password',`
  `client_secret: '8ff02b-b7e-4e8-ab3-8e106c3c',`
  `client_id: 'Objects',`
  `username: 'user1'`
`}));`
`req.end();`

**Response**

`{`
`"access_token": "generated token",`
`"expires_in": 36000,`
`"refresh_expires_in": 1800,`
`"refresh_token": "refresh token",`
`"token_type": "Bearer",`
`"id_token": "id token",`
`"not-before-policy": 0,`
`"session_state": "a4cd0f-643e-418a-b5b8-ad44aff42",`
`"scope": "openid"`
`}`

