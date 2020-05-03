# Verifikasi Email User

## endpoint
    /verify-email/:verify_url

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