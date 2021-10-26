# POST: Server/index.php/user?userId={number}&workspaceId={number}

## 1 Sumary
Add a user to a workspace

***

## 2 Optional parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| userId         | number    | not null          |
| workspaceId    | number    | not null          |


***

## 3 Body parameters
none

## 4. Respone data when success

```
{
    "message": "Success"
}

when user has already in the workspace
{
    "message": "User has already in the workspace"
}

```

## 5. Respone data when not success

```
when User or Workspace not found
{
    "message": "User or Workspace not found"
}

when provided invalid parameters (<=0)
{
    "message": "Invalid parameters."
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Get all users successfully     |
| 404 Not Found    | user or workspace not found in the database     |
| 400 Bad Request    | Invalid card id.     |