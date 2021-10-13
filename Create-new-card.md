# POST: Server/index.php/card?columnId={int}

## 1 Sumary
Create a card in a column.

***

## 2 Optional parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| columnId      | number    | not null          |


***

## 3 Body parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| title      | string    |    none    |
| description       | string    |      none     |

## 4. Respone data when success

```
{
    "message": "Success"
}

```
## 5. Respone data when not success (missing url param)

```
{
    "message": "Invalid columnId."
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Create successfully      |
| 400 Bad Request | Create error |