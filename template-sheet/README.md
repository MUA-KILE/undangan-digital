# Template Spreadsheet Undangan Digital

1. Buat Google Spreadsheet baru di Drive, misalnya "UNDANGAN DIGITAL".
2. Import tiap CSV di folder ini sebagai tab: UNDANGAN, GALERI, TAMU, UCAPAN, RSVP
   (File > Import > Upload > Insert new sheet(s)), atau jalankan
   `setupUndanganSpreadsheet()` di editor Apps Script setelah langkah 3.
3. Salin ID spreadsheet (bagian URL di antara /d/ dan /edit), lalu di Apps Script
   Project Settings > Script Properties tambahkan:
   `UNDANGAN_SPREADSHEET_ID` = ID tersebut.
4. Isi kolom `value` di tab UNDANGAN. Foto galeri: satu URL foto per baris di GALERI.
   Daftar tamu untuk link personal `?to=Nama+Tamu` dicatat di TAMU (nama, grup).
5. UCAPAN dan RSVP terisi otomatis dari undangan; jangan diubah headernya.
   Selama property belum diatur / nama mempelai kosong, undangan menampilkan data contoh.

## Kode unik tamu (?k=A7K9)

Di tab TAMU isi kolom `kode` tiap tamu (huruf/angka 4-12, mis. A7K9, unik
per tamu). Link kode di kolom `link_kode` bisa otomatis dengan rumus ini
di E2 (locale Indonesia, pemisah `;`):

```
=ARRAYFORMULA(IF(D2:D="";"";"https://mua-kile.github.io/undangan-digital/?k="&UPPER(D2:D)))
```

Tamu yang membuka link kode: namanya tampil otomatis di cover, kolom
nama RSVP/ucapan terkunci atas nama tamu itu, dan baris RSVP/UCAPAN
tercatat beserta `kode`-nya. Kolom `dibuka_terakhir` dan `jumlah_dibuka`
terisi otomatis saat undangan dibuka (maksimal tercatat sekali per
5 menit per kode). Link lama `?to=Nama+Tamu` tetap bisa dipakai.
