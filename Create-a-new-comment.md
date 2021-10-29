#POST: /Server/index.php/comment?uid={number}&cardId={number}

## 1 Sumary
Create a comment in a card

***

## 2 Optional parameters

| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| cardId      | number    | not null          |
| uid      | number    | not null          |

***

## 3 Body parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| content      | string      | not null          |


## 4. Respone data when success

```
{
    "id": "617bb2af1e906",
    "content": "alo alo123123123",
    "cardid": "1",
    "uid": "1",
    "created_at": "2021-10-29 15:37:03"
}

```
## 5. Response data when not success (cardId <= 0 or cardId not available in database)

```
null

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Get successfully     |