# User Me

## endpoint
    /auth/me

## method
    POST

## form data
* token : token user

## success response
```
{
    status: 200,
    result: {
        id: 1,
        fullname: "Isnanda Muhammad",
        username: "isnanda.muhammad",
        email: "isndmz@gmail.com",
        token: JWT-TOKEN
    }
}
```