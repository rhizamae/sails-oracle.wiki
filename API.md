# Overview
Session API. 

* Available version: **v1**

## URLs
| Environment | Domain |
|--------|-------------|
| Dev | http://52.26.172.53:8085|
| Staging | Coming soon|
| Prod | Coming soon|

# Contents
* [API](#api)
    * [Endpoints](#apiendpoints)
    * [Error Responses](#errorresponse)
  

# <a name="apiendpoints"></a>API

#### API Endpoints

| Method| Resource| Description|
|------------|-------------------------------------|--------------------|
| **POST**  | [`:version/sessions`](#createsession) |Create user session. |
| **GET**  | [`:version/sessions/:customer_uuid`](#getsession) |Check if session is still valid. |
| **DELETE**  | [`:version/sessions/:customer_uuid`](#deletesession) |Logout/delete session. |
| **POST**  | [`:version/tokens`](#createtoken) |Generate token. |
| **POST**  | [`:version/tokens/validate`](#validatetoken) |Validate token. |


### `POST` <a name="createsession"></a> /:version/sessions
 * Generate session

#### Request Parameters
|Parameter|Tags|Description|
|---------|----|-----------|
|**customer_id**|`string`| Customer's ID. |

#### Sample Request

```json
{
  "customer_id" : "001311207"
}
```

#### Responses
| Status Code | Response | Description |
|-------------|----------|-------------|
| `200` | [See sample response](#s-createsession) |Success |
| `401` | [**code** : -1 <br> **message** : *paramater error spiels* ](#sampleerror) | Missing/invalid parameters. |

#### <a name="s-createsession"></a> Sample Response
```json
{
  "message": "Customer session successfully created.",
  "customer_uuid": "7ae3bc78-871d-46a2-9618-1e57f7d38d1e"
}
```

### `GET` <a name="getsession"></a> /:version/sessions/:customer_uuid
 * Retrieve session details

#### Request Parameters
|Parameter|Tags|Description|
|---------|----|-----------|
|**customer_uuid**|`string`| Customer's uuid generated after creating a session. |

#### Sample Request

```json
http://localhost:8084/v1/sessions/72aeb1b8-656b-4088-b32d-cff526e7ce7b
```

#### Responses
| Status Code | Response | Description |
|-------------|----------|-------------|
| `200` | [See sample response](#s-getsession) |Success |
| `401` | [**code** : -6 <br> **message** : *No existing session for this user.* ](#sampleerror) | Not authorized. |

#### <a name="s-getsession"></a> Sample Response
```json
{
  "customer_id": "001311207",
  "created_at": "Mon May 29 2017 17:21:23 GMT+0800 (HKT)"
}
```

### `DELETE` <a name="deletesession"></a> /:version/sessions/:customer_uuid
 * Delete session

#### Request Parameters
|Parameter|Tags|Description|
|---------|----|-----------|
|**customer_uuid**|`string`| Customer's uuid generated after creating a session. |

#### Sample Request

```json
http://localhost:8084/v1/sessions/72aeb1b8-656b-4088-b32d-cff526e7ce7b
```

#### Responses
| Status Code | Response | Description |
|-------------|----------|-------------|
| `200` | [See sample response](#s-deletesession) |Success |

#### <a name="s-deletesession"></a> Sample Response
```json
{
  "message": "Session deleted."
}
```

### `POST` <a name="createtoken"></a> /:version/tokens
 * Generate token

#### Request Parameters
|Parameter|Tags|Description|
|---------|----|-----------|
|**type**|`string`| Type of data to tokenize. |
|**protected_value**|`string`| Value to tokenize e.g. account number. |
|**customer_uuid**|`string`| Customer's uuid/session id. |

#### Sample Request

```json
{
	"type": "account_token",
	"protected_value": "123456789012",
	"customer_uuid": "7ae3bc78-871d-46a2-9618-1e57f7d38d1e"
}
```

#### Responses
| Status Code | Response | Description |
|-------------|----------|-------------|
| `200` | [See sample response](#s-createtoken) |Success |
| `400` | [**code** : -1 <br> **message** : *paramater error spiels* ](#sampleerror) | Missing/invalid parameters. |
| `401` | [**code** : -6 <br> **message** : *No existing session for this user.* ](#sampleerror) | Not authorized. |


#### <a name="s-createtoken"></a> Sample Response
```json
{
  "token": "rY5CFD9ja3as2I/pjApncClPWJnLkRGd3jSJ9BGlmLMX9eWAdsJndzKS16DVF3BhWo+WtdPL5fbGnP6vhVaaGpXRJx4YMtLA2TLV3L7OdL9IjqIbMKmYnJu0XHqP5cXpCjxXpzKnkxp8dvabqiJOnoparw=="
}
```

### `POST` <a name="validatetoken"></a> /:version/tokens/validate
 * Validate token

#### Request Parameters
|Parameter|Tags|Description|
|---------|----|-----------|
|**token**|`string`| Token to validate. |

#### Sample Request

```json
{
  "token": "rY5CFD9ja3as2I/pjApncClPWJnLkRGd3jSJ9BGlmLMX9eWAdsJndzKS16DVF3BhWo+WtdPL5fbGnP6vhVaaGpXRJx4YMtLA2TLV3L7OdL9IjqIbMKmYnJu0XHqP5cXpCjxXpzKnkxp8dvabqiJOnoparw=="
}
```

#### Responses
| Status Code | Response | Description |
|-------------|----------|-------------|
| `200` | [See sample response](#s-validatetoken) |Success |
| `400` | [**code** : -1 <br> **message** : *Missing/invalid parameters.* ](#sampleerror) | Missing/invalid parameters. |
| `401` | [**code** : -4 <br> **message** : *Not authorized. Malformed token.* ](#sampleerror) | Not authorized. |
| `401` | [**code** : -5 <br> **message** : *Not authorized. Token already expired.* ](#sampleerror) | Not authorized. |
| `401` | [**code** : -6 <br> **message** : *No existing session for this user.* ](#sampleerror) | Not authorized. |

#### <a name="s-validatetoken"></a> Sample Response
```json
{
  "protected_value": "123456789012",
  "created_at": "Mon May 29 2017 17:31:12 GMT+0800 (HKT)"
}
```

## <a name="errorresponse"></a>Error Responses

#### Error Codes

|Status|Code|Description|
|-----------|---------|---------------|
|  400 |-1|Missing/invalid parameters.|
|  500 |-2|Internal server error.|
|  404 |-3|Not found.|
|  401 |-4|Not authorized. Malformed token.|
|  401 |-5|Not authorized. Token already expired.|
|  401 |-6|No existing session for this user.|

#### <a name="sampleerror"></a> Sample Error Response
```json
{
    "error": {
        "code": "xxx",
        "message": "Error message", 
        "param": [
          {
            "field": "Field name",
            "desc": "Description"
          }
        ]
    }
}
```