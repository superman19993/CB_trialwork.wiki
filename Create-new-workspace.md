# POST index.php/workspace

## 1 Sumary
Create new workspace

***

## 2 Optional parameters
none

***

## 3 Body parameters
| Parameter name | Description | Input requirement |
| -----          |    -----    |     -----     |
| workspace_name | String      | not null      |


## 4. Respone data when success

```
{
  createdQuestion: {
    id: string,
    workspace_name: string,
    uid: string,
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | User create new workspace successfully, get createdWorkspace in respone.data      |
| 400 Bad Request Error  | Wrong credentials provided |