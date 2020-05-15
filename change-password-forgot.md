# Change Password Forgot

## endpoint
    /auth/forgot-password/:forgot_url
    ex: /auth/forgot-password/44ac66f25a51fd9092c9cdb07dcb557d

## method
    POST

## form data
* password : password baru user

## success response
```
{
    status: 200,
    messages: "password berhasil di update",
}
```