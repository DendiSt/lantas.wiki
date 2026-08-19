# 10. MVP Scope[cite: 12]

## MVP Objective
Membuktikan bahwa memindahkan proses form izin dari kertas fisik ke portal web mandiri dapat memangkas waktu antre siswa dan mempercepat validasi oleh TU[cite: 12].

## Must Have
- Form input pengajuan izin mandiri untuk siswa[cite: 12].
- Tampilan riwayat pengajuan beserta statusnya untuk siswa[cite: 12].
- Tampilan tabel daftar pengajuan masuk untuk Admin/TU[cite: 12].
- Fitur ubah status (Approve/Reject) untuk Admin/TU[cite: 12].

## Should Have
- Tampilan indikator metrik ringkasan di dashboard Admin (misal: Total Pending, Total Approved)[cite: 12].
- Filter pencarian nama siswa di dashboard Admin[cite: 12].

## Could Have
- Ekspor data perizinan ke format PDF atau Excel[cite: 12].

## Not Now
- Notifikasi otomatis ke WhatsApp orang tua atau guru[cite: 12].
- Sistem autentikasi Multi-Role yang kompleks (MVP cukup menggunakan hardcoded/simple login session)[cite: 12].

## MVP Core Flow
Siswa login -> Mengisi form izin -> Status pending -> TU melihat di tabel -> TU klik Approve -> Status di layar siswa berubah menjadi hijau (Approved)[cite: 12].

## MVP Success Criteria
- [ ] Siswa dapat mengirimkan pengajuan tanpa error[cite: 12].
- [ ] Data tersimpan di database SQLite dan muncul seketika di dashboard Admin TU[cite: 12].