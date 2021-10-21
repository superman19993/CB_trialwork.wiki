# GET index.php/workspace

## 1 Sumary
Get all user's workspaces

***

## 2 Optional parameters
none

***

## 3 Body parameters
none

## 4. Respone data when success

```
{
  data: [{
    id: string,
    workspace_name: string,
    uid: string
 }]
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | User get all workspaces successfully, get workspaces in respone.data      |
| 400 Bad Request Error  | Wrong credentials provided |