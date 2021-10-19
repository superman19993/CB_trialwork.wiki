# GET: Server/index.php/checklist

## 1 Sumary
Create a checklist in a card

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
## 5. Respone data when not success (No checklist available)

```
{
    "message": "No checklists found."
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Create successfully      |