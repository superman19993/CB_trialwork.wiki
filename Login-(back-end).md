# POST: Server/index.php/user

## 1 Sumary
take username and password then get their information, if success, set $_SESSION['username'].

***

## 2 Optional parameters
None

***

## 3 Body parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| username       | string    | not null          |
| password       | string    | not null          |

## 4. Respone data when success

```
{
    "id": "1",
    "email": "email@gmail.com",
    "username": "user1",
    "password": "123"
}

```
## 5. Respone data when not success (missing an attribute in body parameter)

```
{
    "message": "username or password is not provided"
}

```

## 5.2. Respone data when not success (Wrong username or password provided)

```
{
    "message": "Wrong username or password provided"
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Get user and set session variable successfully      |
| 400 Bad Request | missing an attribute in body parameter |