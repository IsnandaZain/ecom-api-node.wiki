# Verifikasi Email User

## endpoint
    /verify-email/:verify_url
    ex: /verify-email/893a217be5a1a821c927f6e43678e88b

## method
    POST

## form data
* token : token verifikasi email

## success response
```
{
    status: 200,
    messages: "email berhasil diverifikasi",
}
```