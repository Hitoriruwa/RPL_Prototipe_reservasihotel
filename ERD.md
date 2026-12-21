# ERD Sistem Reservasi Hotel

```mermaid
erDiagram
PENGGUNA ||--o{ RESERVASI : membuat
PENGGUNA |o--o{ HOTEL : mengelola
HOTEL ||--o{ TIPE_KAMAR : memiliki
HOTEL ||--o{ HOTEL_FASILITAS : punya
FASILITAS ||--o{ HOTEL_FASILITAS : dipakai
TIPE_KAMAR ||--o{ TIPE_FASILITAS : punya
FASILITAS ||--o{ TIPE_FASILITAS : dipakai
TIPE_KAMAR ||--o{ UNIT_KAMAR : terdiri
TIPE_KAMAR ||--o{ RATE_PLAN : menawarkan
TIPE_KAMAR ||--o{ STOK_HARIAN : "kuota per tanggal"
RATE_PLAN ||--o{ HARGA_HARIAN : "harga per tanggal"
RESERVASI ||--|{ DETAIL_RESERVASI : berisi
RATE_PLAN ||--o{ DETAIL_RESERVASI : dipilih
DETAIL_RESERVASI ||--o{ PENEMPATAN : ditempatkan
UNIT_KAMAR ||--o{ PENEMPATAN : menerima
PROMO |o--o{ RESERVASI : memotong
RESERVASI ||--o{ PEMBAYARAN : dibayar
PEMBAYARAN ||--o{ REFUND : dikembalikan
RESERVASI ||--o| ULASAN : diulas
HOTEL ||--o{ FOTO : menampilkan
TIPE_KAMAR |o--o{ FOTO : menampilkan
PENGGUNA {int id_pengguna PK
string nama
string email UK
string no_hp
string password_hash
enum role}
HOTEL {int id_hotel PK
int id_mitra FK
string nama
string kota
string alamat
int bintang
decimal latitude
decimal longitude
time jam_checkin
time jam_checkout
string zona_waktu
decimal komisi_persen
enum status_verifikasi}
TIPE_KAMAR {int id_tipe PK
int id_hotel FK
string nama
int kapasitas
int luas_m2
string tempat_tidur}
UNIT_KAMAR {int id_unit PK
int id_tipe FK
string nomor
int lantai
enum status}
FASILITAS {int id_fasilitas PK
string nama
enum kategori}
HOTEL_FASILITAS {int id_hotel PK,FK
int id_fasilitas PK,FK
string jam_operasional}
TIPE_FASILITAS {int id_tipe PK,FK
int id_fasilitas PK,FK}
RATE_PLAN {int id_rate PK
int id_tipe FK
string nama
bool sarapan
bool bisa_refund
int batas_batal_hari}
STOK_HARIAN {int id_tipe PK,FK
date tanggal PK
int allotment
int ditahan
int terjual}
HARGA_HARIAN {int id_rate PK,FK
date tanggal PK
decimal harga}
RESERVASI {int id_reservasi PK
string kode_booking UK
int id_pengguna FK
int id_promo FK
string nama_tamu
string permintaan_khusus
date tgl_checkin
date tgl_checkout
datetime hold_berakhir
decimal pajak
decimal diskon
decimal total
enum status}
DETAIL_RESERVASI {int id_detail PK
int id_reservasi FK
int id_rate FK
int jumlah_kamar
decimal subtotal}
PENEMPATAN {int id_detail PK,FK
int id_unit PK,FK}
PROMO {int id_promo PK
string kode UK
decimal persen
date berlaku_sampai}
PEMBAYARAN {int id_pembayaran PK
int id_reservasi FK
string metode
decimal jumlah
enum status
datetime waktu_bayar}
REFUND {int id_refund PK
int id_pembayaran FK
decimal jumlah
enum status}
ULASAN {int id_ulasan PK
int id_reservasi FK
int rating
string komentar}
FOTO {int id_foto PK
int id_hotel FK
int id_tipe FK
string url}
```
