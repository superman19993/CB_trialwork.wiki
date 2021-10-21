# Post /index.php/auth/register

## 1. Summary

Sign Up new user

## 2. Optional Parameters

None

## 3. Body parameters

| Parameter name | Description | Input requirement |
| -----          |    -----    |         -----     |
| email       | String      | not null      |
| username       | String      | not null      |
| password       | String      | not null      |
| confirmPassword       | String      | not null      |

## 4. Respone data when success

```
{
  email: String,
  username: String,
  id: number
}
```

## 5. Response Code

| Response Code | Description |
| -----          |    -----    |
| 201 OK      | Sign Up user success      |
| 400 Bad Request Error  |Your Email has been taken! <br> Your Username has been taken! <br>Password and Confirmation are not identical. |
