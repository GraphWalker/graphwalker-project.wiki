## SetData
The Websocket message command `setData` is used to run javascript for the current model.
 
**Request**

```json
{
  "command":"setData",
  "action": "some_data = 1425; some_other_data = 3.14;"
}
```

**Response**

If the request was successful **"success"** will be **"true"**.

An example of a setData response.

```json
{
  "success":true,
  "command":"setData"
}
```