# POST: Server/index.php/column

## 1 Sumary
Create a column

***

## 2 Optional parameters
None

***

## 3 Body parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| column_name      | string    | not null          |
| workspace_id       | number    | not null          |

## 4. Respone data when success

```
{
    "message": "Success"
}

```
## 5. Respone data when not success (missing an attribute in body parameter)

```
{
    "message": "Invalid input"
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Create successfully      |
| 400 Bad Request | Create error |