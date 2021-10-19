# POST: Server/index.php/checklist?cardId={number}

## 1 Sumary
Create a checklist in a card

***

## 2 Optional parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| cardId      | number    | not null          |


***

## 3 Body parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| title      | string    |    none    |
| status       | number    |      0 or 1    |

## 4. Respone data when success

```
{
    "message": "Success",
    "data": {
        "title": "test store",
        "status": 0,
        "cardId": "1",
        "id": 4
    }
}

```
## 5. Respone data when not success (missing url param or cardId <= 0)

```
{
    "message": "Invalid card id."
}

```
## 5.2 Respone data when not success (cardId not available in db)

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