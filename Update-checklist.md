# PUT: Server/index.php/checklist?id={number}

## 1 Sumary
Update checklists in a card

***

## 2 Optional parameters

| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| id     | number    | not null          |

***

## 3 Body parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| title      | string    | optional          |
| status      | number    | optional          |

***

## 4. Respone data when success

```
{
    "data": {
        "title": "test edit123123123",
        "status": 0,
        "id": "2",
        "cardid": "1"
    },
    "message": "Success"
}

```
## 5. Response data when not success (missing id value)

```
{
    "message": "No id provided."
}

```
## 5.2 Response data when not success (Checklist not found)

```
{
    "message": "Checklist not found"
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Update successfully     |
| 400 OK      | Bad request      |