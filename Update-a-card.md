# Put: Server/index.php/card?columnId={number}&cardId={number}

## 1 Sumary
Update a card in a column.

***

## 2 Optional parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| columnId      | number    | not null          |
| cardId      | number    | not null          |


***

## 3 Body parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| title      | string    |    optional    |
| description       | string    |      optional     |

## 4. Respone data when success

```
{
    "message": "Success"
}

```
## 5. Respone data when not success (invalid cardId)

```
{
    "message": "Card not found."
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Create successfully      |
| 400 Bad Request | Create error |