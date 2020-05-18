# Create Product

## endpoint
    /dashboard/product/create

## method
    POST
## form data
* title : judul / nama produk
* description : dekripsi produk
* color [list] : daftar warna produk
* size [list] : daftar ukuran produk
* material [list] : daftar bahan produk
* price : harga produk
* stok : stok produk
* photo_product [list] : daftar foto produk

## success response
```
{
    status: 200,
    product: {
        title: "Krudung Rabbani",
        description: "ini krudung rabbani",
        color: ["Putih", "Kuning", "Hijau"],
        size: ["L", "M", "S"],
        material: ["Katun", "Sutra"],
        price: 50000,
        stok: 520,
        photo_product: [
            {
                id: 1,
                image_url: https://..../files/....
                image_thumb_url: https://..../files/....
                image_icon_url: https://...../files/....
            },
            {
                id: 2,
                image_url: https://..../files/....
            },
        ]
    }
}
```