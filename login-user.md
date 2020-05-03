# Login User

## endpoint
    /auth/login

## method
    POST

## form data
* identifier: (bisa di isi username / email dari user)
* passsword : password user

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
        token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NjUsImVtYWlsIjoiYml0YXJ0aWtlbEBnbWFpbC5jb20iLCJjcmVhdGVkX2F0IjoxNTg4NTEwNTI1LCJpYXQiOjE1ODg1MTA1MjV9.pRgICPc8zkfPHXJMUhk4IkbjE6Tt_LLdZn-jkCwyDzo",
        is_suspended: 0,
    }
}
```