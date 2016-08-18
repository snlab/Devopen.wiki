Function Instances Management APIs
==================================

### GET /function/instance ###

**Description**

Get a list of all function instances

**Response**

TBD

### GET /function/instance/<uuid> ###

**Description**

Get the information of a function instance with uuid.

**Response**

TBD

### DELETE /function/<uuid> ###

**Description**

Delete a function with uuid. This will cancel the effect of all function instances which invokes this function.

**Response**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `success` | boolean | *true*, if delete the function successfully, else return *false*. |

### POST /function/instance ###

**Description**

Submit a function execution request. (This will create a new function instance.)

**Parameters**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `invoke` | uuid | invoke the function with the same *uuid* and execute it. |
| `precedence` | list<uuid> | (optional) indicate the precedence of the invoked function. |
| `groupId` | string | (optional) indicate the group id for the invoked function. |

**Response**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `instanceId` | uuid | return the uuid of the submitted function instance. |
| `error` | string | (optional) if error, return error message. |

### DELETE /function/instance/<uuid> ###

**Description**

Delete a function instance with uuid. This will cancel the effect of this function instance.

**Response**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `success` | boolean | *true*, if delete the function successfully, else return *false*. |
