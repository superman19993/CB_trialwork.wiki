# GET: Server/index.php/column

## 1 Sumary
Get all columns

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
            "id": "7",
            "column_name": "column4",
            "workspace_id": "2",
            "cards": [
               {
                  "card_id": 1,
                  "title": "this is a title.",
                  "description": "this is a description" 
               },
               {
                  "card_id": 2,
                  "title": "this is a title2.",
                  "description": "this is a description2." 
               }
            ]
        },
        {
            "id": "5",
            "column_name": "column3",
            "workspace_id": "1",
            "cards": []
        }
    ],
    "message": "Success"
}

```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Get all columns successfully, get cards in respone['data']      |