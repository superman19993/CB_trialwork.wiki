#GET: /Server/index.php/comment?carId={number}

## 1 Sumary
Get all comments in a card

***

## 2 Optional parameters

| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| cardId      | number    | not null          |

***

## 3 Body parameters
none

## 4. Respone data when success

```
{
    "data": [
        {
            "id": "617b964a1f406",
            "content": "alo alo",
            "cardid": "1",
            "uid": "1",
            "created_at": "2021-10-29 13:35:54"
        },
        {
            "id": "617b97c58034f",
            "content": "alo alo123123123",
            "cardid": "1",
            "uid": "1",
            "created_at": "2021-10-29 13:42:13"
        }
    ]
}

```
## 5. Response data when not success (cardId <= 0 or cardId not available in database)

```
{
    "data": []
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Get successfully     |