# DELETE: Server/index.php/column?columnId={number}

## 1 Sumary
Delete a column.

***

## 2 Optional parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| columnId      | number    | available in the column table         |


***

## 3 Body parameters
None

## 4. Respone data when success

```
{
    "message": "Success"
}

```
## 5. Respone data when not success (invalid columnId)

```
{
    "message": "Column not found."
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Delete successfully      |
| 400 Bad Request | error |