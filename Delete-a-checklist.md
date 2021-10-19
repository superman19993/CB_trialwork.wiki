# DELETE: Server/index.php/checklist?id={number}

## 1 Sumary
Delete a checklist

***

## 2 Optional parameters

| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| id     | number    | not null          |

***

## 3 Body parameters
none

***

## 4. Respone data when success

```
{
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
| 200 OK      | Delete successfully     |
| 400 OK      | Bad request      |