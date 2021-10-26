# GET: Server/index.php/user?workspaceId={number}

## 1 Sumary
Get information of all users participated in the workspace

***

## 2 Optional parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| workspaceId    | number    | not null          |


***

## 3 Body parameters
none

## 4. Respone data when success

```
{
    "data": [
        {
            "id": "1",
            "email": "email@emial.com",
            "username": "phuong",
            "password": "$2y$10$O95hhAuo8aa3cpQEnwBBiOYXoeSTi4aRsd34rXxdtktjEzxUhe5yq"
        },
        {
            "id": "5",
            "email": "email123@email.com",
            "username": "user1",
            "password": "$2y$10$ICyUbaj9uVo/kLjzQTpj2On/Qf9rX6zYVlBrueiuHZYBfF1NOt8WO"
        }
    ],
    "message": "Success"
}

when having no users in workspace
{
    "data": [],
    "message": "No users found."
}

```

## 5. Respone data when not success

```
when having workspaceId <= 0
{
    "message": "Invalid workspace id."
}

```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Get all users successfully     |
| 400 Bad Request    | Invalid workspace id.     |