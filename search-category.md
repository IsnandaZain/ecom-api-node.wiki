# Search Category

## endpoint
    /search/category

## method
    GET

## query parameter
* name: nama dari kategori yang akan dicari (optinal)
* parentID: id parent dari kategori yang akan dicari (optional)

## success response 
```
{
    status: 200,
    category: [
        {
            id: 1,
            name: Kaos,
        },
        {
            id: 2,
            name: Celana,
        }
    ]
}
```