# POST: Server/index.php/user?userId={number}&cardId={number}

## 1 Sumary
Add a user to a card

***

## 2 Optional parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| userId         | number    | not null          |
| cardId         | number    | not null          |


***

## 3 Body parameters
none

## 4. Respone data when success

```
{
    "message": "Success"
}

when user has already in the card
{
    "message": "User has already in the card"
}

```

## 5. Respone data when not success

```
when User or Workspace not found
{
    "message": "User or Card not found"
}

when provided invalid parameters (<=0)
{
    "message": "Invalid parameters."
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Add successfully     |
| 404 Not Found    | user or card not found in the database     |
| 400 Bad Request    | Invalid parameters.     |