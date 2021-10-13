# DELETE: Server/index.php/card?cardId={number}

## 1 Sumary
Delete a card.

***

## 2 Optional parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| cardId      | number    | available in db         |


***

## 3 Body parameters
None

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
| 200 OK      | Delete successfully      |
| 400 Bad Request | error |