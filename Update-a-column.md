# Put: Server/index.php/column?columnId={number}

## 1 Sumary
Update a column.

***

## 2 Optional parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| columnId      | number    | not null          |


***

## 3 Body parameters
| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| column_name     | string    |    optional    |
| workspace_id       | string    |      optional     |

## 4. Respone data when success

```
{
    "message": "Success"
}

```
## 5. Respone data when not success

```
{
    "message": "Column not found."
}
or
{
    "message": "Workspace not found."
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Create successfully      |
| 400 Bad Request | Update error |