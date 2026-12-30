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
