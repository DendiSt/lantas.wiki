# 10. MVP Scope

## MVP Objective
Membuktikan bahwa memindahkan proses form izin dari kertas fisik ke portal web mandiri dapat memangkas waktu antre siswa dan mempercepat validasi oleh TU.

## Must Have
- Form input pengajuan izin mandiri untuk siswa.
- Tampilan riwayat pengajuan beserta statusnya untuk siswa.
- Tampilan tabel daftar pengajuan masuk untuk Admin/TU.
- Fitur ubah status (Approve/Reject) untuk Admin/TU.

## Should Have
- Tampilan indikator metrik ringkasan di dashboard Admin (misal: Total Pending, Total Approved).
- Filter pencarian nama siswa di dashboard Admin.

## Could Have
- Ekspor data perizinan ke format PDF atau Excel.

## Not Now
- Notifikasi otomatis ke WhatsApp orang tua atau guru.
- Sistem autentikasi Multi-Role yang kompleks (MVP cukup menggunakan hardcoded/simple login session).

## MVP Core Flow
Siswa login -> Mengisi form izin -> Status pending -> TU melihat di tabel -> TU klik Approve -> Status di layar siswa berubah menjadi hijau (Approved).

## MVP Success Criteria
- [ ] Siswa dapat mengirimkan pengajuan tanpa error.
- [ ] Data tersimpan di database SQLite dan muncul seketika di dashboard Admin TU.