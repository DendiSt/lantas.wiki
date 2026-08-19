# 09. Feature Specification

## Feature List

| ID | Feature | Priority | Status |
|---|---|---|---|
| F-001 | Form Pengajuan Izin Mandiri (Siswa) | Must | Todo |
| F-002 | Riwayat Pengajuan Izin (Siswa) | Must | Todo |
| F-003 | Tabel Daftar Pengajuan Masuk (Admin/TU) | Must | Todo |
| F-004 | Aksi Persetujuan / Penolakan Izin (Admin/TU) | Must | Todo |

## Feature Details

### F-001 — Form Pengajuan Izin Mandiri

**Objective:**  
Memungkinkan siswa membuat pengajuan izin sekolah secara digital tanpa harus mengambil dan mengisi formulir fisik di loket TU[cite: 3, 10].

**User:**  
Siswa (Primary User)[cite: 10].

**Input:**  
- Jenis Izin (Pilihan: Sakit, Pulang, Keperluan Pribadi)[cite: 10].
- Keterangan / Alasan Izin (Teks bebas)[cite: 10].
- Tanggal / Waktu Izin[cite: 10].

**Process:**  
Sistem memvalidasi kelengkapan form, mencatat identitas siswa yang sedang aktif, menghasilkan ID unik untuk permohonan, dan menyimpannya ke database dengan status awal `PENDING`[cite: 10].

**Output:**  
Pemberitahuan sukses (Toast Notification) kepada siswa dan munculnya entri baru di tabel pengajuan TU secara instan[cite: 10].

**Business Rules:**
- Semua field bersifat wajib diisi (Required)[cite: 10].
- Form tidak dapat dikirimkan jika kolom alasan/keterangan kosong[cite: 10].

**Acceptance Criteria:**
- [ ] Tombol submit memicu validasi form[cite: 10].
- [ ] Modal/form tertutup otomatis dan data tersimpan setelah submit berhasil[cite: 10].

---

### F-002 — Riwayat Pengajuan Izin

**Objective:**  
Memberikan visibilitas langsung kepada siswa terkait status permohonan izin yang telah diajukan[cite: 10].

**User:**  
Siswa[cite: 10].

**Input:**  
User ID / Sesi login siswa[cite: 10].

**Process:**  
Sistem melakukan kueri ke database untuk mengambil seluruh daftar pengajuan yang terkait dengan ID siswa tersebut secara terurut dari yang terbaru[cite: 10].

**Output:**  
Daftar kartu/tabel berisi tanggal pengajuan, jenis izin, alasan, dan badge status (`PENDING`, `APPROVED`, `REJECTED`)[cite: 10].

**Business Rules:**
- Siswa hanya dapat melihat riwayat pengajuan miliknya sendiri[cite: 10].

**Acceptance Criteria:**
- [ ] Menampilkan badge status dengan indikator warna yang sesuai[cite: 10].
- [ ] Menampilkan empty state jika siswa belum memiliki riwayat pengajuan[cite: 10].

---

### F-003 — Tabel Daftar Pengajuan Masuk

**Objective:**  
Menyediakan antarmuka terpusat bagi staf Tata Usaha untuk memantau seluruh permohonan izin siswa di sekolah[cite: 10].

**User:**  
Staf Tata Usaha / Admin[cite: 10].

**Input:**  
Filter status (Semua, Pending, Selesai)[cite: 10].

**Process:**  
Sistem mengambil data permohonan dari seluruh siswa beserta detail kelas dan waktu pengajuannya[cite: 10].

**Output:**  
Tabel ringkas yang menampilkan nama siswa, kelas, jenis izin, waktu pengajuan, status saat ini, dan tombol aksi[cite: 10].

**Business Rules:**
- Data baru yang masuk harus tampil di urutan paling atas[cite: 10].

**Acceptance Criteria:**
- [ ] Tabel memuat data secara cepat dan responsif[cite: 10].
- [ ] Kolom aksi menyediakan tombol untuk verifikasi cepat[cite: 10].

---

### F-004 — Aksi Persetujuan / Penolakan Izin

**Objective:**  
Memungkinkan staf TU menyetujui (Approve) atau menolak (Reject) izin siswa dengan satu kali klik[cite: 10].

**User:**  
Staf Tata Usaha / Admin[cite: 10].

**Input:**  
Klik tombol `Approve` atau `Reject` pada baris pengajuan[cite: 10].

**Process:**  
Sistem memperbarui kolom status permohonan di database dan mencatat timestamp pembaruan[cite: 10].

**Output:**  
Status permohonan berubah dan secara otomatis tersinkronisasi pada tampilan dashboard siswa[cite: 10].

**Business Rules:**
- Aksi ini hanya dapat dilakukan oleh pengguna dengan hak akses Admin/TU[cite: 10].

**Acceptance Criteria:**
- [ ] Perubahan status langsung tercermin pada tabel tanpa perlu me-refresh seluruh halaman[cite: 10].