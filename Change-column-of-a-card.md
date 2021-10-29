#PUT: /Server/index.php/card?cardId={number}

## 1 Sumary
Move a card to another column

***

## 2 Optional parameters

| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| destColId      | number    | not null          |


***

## 3 Body parameters
None


## 4. Respone data when success

```
{
    "message": "Success"
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Get successfully     |