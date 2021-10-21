# DELETE index.php/workspace?wid={id}

## 1 Sumary
Delete user's workspace, col of workspace, relations user of workspace, card of question

***

## 2 Optional parameters
query:
 - wid: string

param: none

***

## 3 Body parameters
none

## 4. Respone data when success

```
{
  success: true,
  message: "Deleted question successfully"
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 200 OK      | User delete workspace successfully     |
| 400 Bad Request Error  | Wrong credentials provided |