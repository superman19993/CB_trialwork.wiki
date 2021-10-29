#DELETE: /Server/index.php/comment?uid={number}&carId={number}&commentId={string}

## 1 Sumary
Delete a comment in a card

***

## 2 Optional parameters

| Parameter name | Data type | Input requirement |
|----------------|-----------|-------------------|
| cardId      | number    | not null          |
| uid      | number    | not null          |
| commentId      | string    | not null          |

***

## 3 Body parameters
None


## 4. Respone data when success

```
{
    "message": "Deleted successfully"
}

```

## 6. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | Get successfully     |