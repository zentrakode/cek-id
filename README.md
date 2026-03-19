# API Cek ID – ZentraKode

API publik untuk mengecek berbagai ID dan akun digital: Dana, OVO, Gopay, Grab, ShopeePay, LinkAja, game, dan tagihan listrik. Metode **POST**, tinggal panggil, langsung dapat response. 🚀

---
## Endpoint

`POST https://zentrakode.my.id/cekid/index.php`

---

## Produk yang Didukung

| Kode Produk | Keterangan |
|-------------|------------|
| CEKOVO      | Cek OVO |
| CEKD        | Cek Dana |
| CEKGJD      | Cek Gopay Driver |
| CEKGJK      | Cek Gopay Customer |
| CEKGRB      | Cek Grab Penumpang |
| CEKGRD      | Cek Grab Driver |
| CEKISAKU    | Cek Isaku |
| CEKSHP      | Cek ShoopePay |
| CEKLINK     | Cek LinkAja |
| CEKAOV      | Cek AOV |
| CEKCODM     | Cek CODM |
| CEKFF       | Cek FF |
| CEKML       | Cek ML |
| CEKPLN      | Cek PLN |
| CPLA        | Cek Tagihan Listrik |

---

## Parameter

| Parameter | Tipe | Keterangan |
|-----------|------|------------|
| product   | string | Kode produk di atas |
| dest      | string | Nomor / ID tujuan |

---

## Contoh Request + Response


### HTML FORM
```

<form action="https://zentrakode.my.id/cekid/index.php" method="POST">
  <label>Produk:</label>
  <input type="text" name="product" value="CEKD">
  <label>Nomor / ID:</label>
  <input type="text" name="dest" value="081944507757">
  <button type="submit">Cek ID</button>
</form>
```

### JAVASCRIPT FETCH
```
<script>
fetch("https://zentrakode.my.id/cekid/index.php", {
  method: "POST",
  headers: { "Content-Type": "application/x-www-form-urlencoded" },
  body: new URLSearchParams({ product: "CEKD", dest: "081944507757" })
})
.then(res => res.json())
.then(data => console.log(data))
.catch(err => console.error(err));
</script>
```
### CURL
```
curl -X POST https://zentrakode.my.id/cekid/index.php \
-d "product=CEKD" \
-d "dest=081944507757"
```


### SUKSES
```
{
  "produk": "CEKD",
  "nomor": "081944507757",
  "sn": "DANA/DNID KHUXXXX ARDXXX",
  "status": "SUCCESS"
}
```

### GAGAL / TIMEOUT
```
{
  "produk": "CEKD",
  "nomor": "081944507757",
  "status": "FAILED"
}
```

### DATA KOSONG (400) 
```
{
  "status": "error",
  "msg": "data kosong"
}
```

### PRODUK TIDAK VALID (422) 
```
{
  "status": "error",
  "msg": "produk tidak valid"
}
```

### NOMOR / ID TIDAK VALID (422) 
```
{
  "status": "error",
  "msg": "nomor/ID harus angka 5–20 digit"
}
```

### LIMIT PER IP TERLAMPAUI (429) 
```
{
  "status": "error",
  "msg": "limit 50 request per menit per IP"
}
```

### SERVER DOWN
```
{
  "status": "error",
  "msg": "koneksi database gagal"
}
```
