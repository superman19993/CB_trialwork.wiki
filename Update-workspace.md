# PUT index.php/workspace?wid={id}

## 1 Sumary
Updated user's workspace

***

## 2 Optional parameters
params:
 - wid: string

query: none

***

## 3 Body parameters
| Parameter name | Description | Input requirement |
| -----          |    -----    |     -----     |
| workspace_name | String      | none          |

## 4. Respone data when success

```
{
  updatedQuestion: {
    id: string,
    workspace_name: string,
    uid: string,
 }
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | User update workspace successfully, get updatedWorkspace in respone.data      |
| 400 Bad Request Error  | Wrong credentials provided |