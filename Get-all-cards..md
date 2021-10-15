# GET: Server/index.php/card

## 1 Sumary
Get all cards

***

## 2 Optional parameters
none

***

## 3 Body parameters
none

## 4. Respone data when success

```
{
    "data": [
        {
            "id": "22",
            "card_name": "testing",
            "description": "this is a test",
            "columnid": "3"
        },
        {
            "id": "21",
            "card_name": "",
            "description": "this is a test",
            "columnid": "3"
        },
        {
            "id": "15",
            "card_name": "card123123123123123123",
            "description": "des3",
            "columnid": "5"
        },
        {
            "id": "7",
            "card_name": "card1",
            "description": "des1",
            "columnid": "8"
        }
    ],
    "message": "Success"
}

```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Get all cards successfully      |