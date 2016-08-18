Function Instances Management APIs
==================================

### GET /function ###

**Description**

Get a list of all function.

**Response**

List\<Object\>.

| Name | Type | Description |
| ---- | ---- | ----------- |
| `functionId` | uuid | The *uuid* of function. |
| `function` | Object | The information of function. (Same as [this response](#get-functionuuid).) |

### GET /function/*\<uuid\>* ###

**Description**

Get the information of a function with *uuid*.

**Response**

Object. (Function)

| Name | Type | Description |
| ---- | ---- | ----------- |
| `parameters` | list<object> | The description of the parameter list. |
| `description` | string | (Optional) The description of the function. |

Object. (Parameter)

| Name | Type | Description |
| ---- | ---- | ----------- |
| `parameter` | string | The name of the parameter. |
| `type` | string | The data type of the parameter. |
| `description` | string | (Optional) The description of the parameter. |

### DELETE /function/*\<uuid\>* ###

**Description**

Delete a function with *uuid*. This will cancel the effect of all function instances which invokes this function.

**Response**

Object.

| Name | Type | Description |
| ---- | ---- | ----------- |
| `success` | boolean | *true*, if delete the function successfully, else return *false*. |

### GET /instance ###

**Description**

Get a list of all function instances.

**Response**

List\<Object\>.

| Name | Type | Description |
| ---- | ---- | ----------- |
| `instanceId` | uuid | The *uuid* of function instance. |
| `instance` | object | The information of function instance. (Same as [this response](#get-instanceuuid).) |

### GET /instance/*\<uuid\>* ###

**Description**

Get the information of a function instance with *uuid*.

**Response**

Object. (Function Instance)

| Name | Type | Description |
| ---- | ---- | ----------- |
| `invoke` | uuid | The *uuid* of invoked function. |
| `status` | string | The status of the function instance. The optional value is *pending*, *running* or *finished*. |
| `groupId` | uuid | (Optional) The group id of the function instance. |
| `parameters` | list<object> | The value of the parameters which are submitted. |

### POST /instance ###

**Description**

Submit a function execution request. (This will create a new function instance.)

**Parameters**

Object.

| Name | Type | Description |
| ---- | ---- | ----------- |
| `invoke` | uuid | invoke the function with the same *uuid* and execute it. |
| `parameters` | list<object> | send parameter list to fast system. |
| `precedence` | list<uuid> | (optional) indicate the precedence of the invoked function. |
| `groupId` | string | (optional) indicate the group id for the invoked function. |

**Response**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `instanceId` | uuid | return the *uuid* of the submitted function instance. |
| `error` | string | (optional) if error, return error message. |

### DELETE /instance/*\<uuid\>* ###

**Description**

Delete a function instance with *uuid*. This will cancel the effect of this function instance.

**Response**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `success` | boolean | *true*, if delete the function successfully, else return *false*. |
