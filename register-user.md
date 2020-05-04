# Register User

## endpoint
    /auth/register

## method
    POST

## form data
* email : email dari user
* fullname : nama lengkap dari user
* roles : role user (default: user)
* passsword : password user
* confirm password : konfirmasi password user

## success response
```
{
    status: 200,
    result: {
        id: 1,
        username: "isnanda.muhammad",
        fullname: "Isnanda Muhammad Zain",
        roles: "user",
        email: "isndmz@gmail.com",
    }
}
```

## error response
```
{
    status: 400, etc
    messages: "error message"
}
```