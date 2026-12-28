# Modul 4 - Pemrograman Dasar Lanjutan

Kumpulan contoh dan latihan Python untuk mempelajari **tipe data, fungsi, modul, package, tanggal dan waktu, serta penggunaan paket tambahan**. Contoh-contoh di folder ini merupakan program latihan; jalankan satu file pada satu waktu sesuai topik yang ingin dipelajari.

## Daftar isi project

### Tipe data dan fungsi

- `ContohTipeData.py` — contoh nilai integer, float, string, dan boolean.
- `matematika.py` — modul buatan sendiri yang berisi fungsi tambah, kurang, kali, dan bagi.
- `main.py` — kalkulator interaktif yang meminta operasi dan angka dari pengguna, lalu memakai fungsi pada `matematika.py`.
- `expl.py` — contoh menghitung akar kuadrat dengan iterasi metode Newton-Raphson.

### Modul bawaan Python

- `ImportModul_math.py` — contoh memakai fungsi `sqrt()` dari modul `math`.
- `LatihanImportMath.py` — latihan akar kuadrat, sinus, konversi derajat ke radian, dan faktorial.
- `PaketModulBawaan.py` — contoh memakai `math` dan `datetime`.
- `LatihanImportDateTime.py` — menampilkan tanggal/waktu sekarang dan menghitung selisih hari dengan tanggal yang dimasukkan.
- `ImportModul_BuiltIn.py` — contoh sederhana menghitung akar kuadrat dengan `math.sqrt()`.

### Modul dan package buatan sendiri

- `AliasingModul.py` — mengimpor `matematika.py` menggunakan alias `m`.
- `my_package/modul1.py` — mendefinisikan fungsi `halo()`.
- `my_package/__init__.py` — file penanda package; saat ini isinya kosong.
- `main_package.py` — mengimpor package `my_package` dan menjalankan `modul1.halo()`.

### Paket tambahan dan request web

- `InstalPaketPIP.py` — contoh mengirim HTTP GET ke API GitHub menggunakan paket `requests`.
- `TestRequest.py` — contoh mengirim HTTP GET ke situs web dan menampilkan isi respons jika berhasil.

> Nama `InstalPaketPIP.py` adalah nama file contoh; file ini tidak memasang paket secara otomatis. Paket `requests` perlu dipasang melalui terminal jika belum tersedia.

## Persiapan

1. Pasang Python 3.
2. Buka terminal di folder project.
3. Untuk menjalankan contoh `requests`, pasang paketnya (jika diperlukan):

   ```powershell
   python -m pip install requests
   ```

   Di Windows, jika perintah `python` tidak tersedia, coba:

   ```powershell
   py -m pip install requests
   ```

## Menjalankan program

Jalankan satu file dari terminal:

```powershell
python main.py
```

Contoh lain:

```powershell
python main_package.py
python LatihanImportMath.py
python LatihanImportDateTime.py
```

Di Windows, `py nama_file.py` dapat digunakan sebagai pengganti `python nama_file.py` jika Python Launcher tersedia. Beberapa program akan meminta masukan melalui terminal.

## Konsep yang dipelajari

- **Variabel dan tipe data** menyimpan nilai seperti bilangan bulat (`int`), bilangan desimal (`float`), teks (`str`), dan benar/salah (`bool`).
- **Fungsi** dibuat dengan `def`. Parameter menerima masukan, sedangkan `return` mengembalikan hasil untuk digunakan oleh pemanggil.
- **Modul** adalah file Python yang dapat diimpor dengan `import`. Contohnya, `matematika.py` digunakan oleh `main.py`.
- **Alias modul** memberi nama singkat saat impor, misalnya `import matematika as m`.
- **Package** mengelompokkan modul di dalam folder, seperti `my_package`.
- **Modul standard library** seperti `math` dan `datetime` disediakan bersama Python.
- **Paket pihak ketiga** seperti `requests` dipasang terpisah, biasanya menggunakan `pip`.
- **Penanganan kesalahan** dengan `try`/`except` membantu program merespons masukan yang tidak valid atau kegagalan request.
- **HTTP GET** meminta data dari alamat web. Koneksi internet diperlukan dan respons dari situs dapat berubah.

## Catatan belajar

- `math.sin()` menerima sudut dalam **radian**. Gunakan `math.radians()` untuk mengubah derajat ke radian.
- `math.sqrt()` hanya menghitung akar kuadrat riil untuk angka nonnegatif; `math.factorial()` memerlukan bilangan bulat nonnegatif.
- `LatihanImportDateTime.py` mengharapkan tanggal yang valid. Masukan seperti bulan `13` akan menghasilkan kesalahan.
- Contoh HTTP memerlukan koneksi internet. `TestRequest.py` dapat menampilkan respons yang panjang karena mencetak isi halaman.
- Beberapa file menjalankan kode langsung saat dijalankan maupun saat diimpor. Karena itu, jalankan contoh secara terpisah dan perhatikan jika program meminta input atau mengakses internet.
