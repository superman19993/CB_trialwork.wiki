# GET: Server/index.php/checklist?cardId={number}

## 1 Sumary
Get checklists in a card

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
            "id": "15",
            "title": "test store",
            "status": "0",
            "cardid": "1"
        },
        {
            "id": "11",
            "title": "test store",
            "status": "0",
            "cardid": "1"
        },
        {
            "id": "7",
            "title": "test store",
            "status": "0",
            "cardid": "1"
        },
        {
            "id": "4",
            "title": "test store",
            "status": "0",
            "cardid": "1"
        },
        {
            "id": "3",
            "title": "test store",
            "status": "0",
            "cardid": "1"
        },
        {
            "id": "2",
            "title": "test edit123123123",
            "status": "0",
            "cardid": "1"
        }
    ],
    "message": "Success"
}

```
## 5. Response data when not success (cardId <= 0)

```
{
    "message": "Invalid card id."
}

```
## 5.2 Response data when not success (Checklist not found)

```
{
    "message": "No checklist found."
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Get successfully     |
| 400 OK      | Bad request      |