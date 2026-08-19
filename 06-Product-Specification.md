# 06. Product Specification

## Feature
Self-Service Permission Request (Pengajuan Izin Mandiri).

## Objective
Memberikan akses instan bagi siswa untuk membuat dokumen pengajuan digital.

## User
Siswa.

## User Story
> As a Siswa, I want to submit my permission request via a web form, so that I can save my break time and avoid physical queues.

## User Flow
1. Siswa login ke Dashboard LANTAS.
2. Siswa menekan "+ Buat Pengajuan Baru".
3. Siswa memilih jenis izin, durasi, dan keterangan.
4. Siswa menekan "Submit".

## Business Rules
- Form tidak bisa disubmit jika keterangan/jenis izin kosong.
- Status default pengajuan baru adalah "Pending".

## UI Requirements
- Menggunakan komponen Form shadcn/ui.
- Tombol aksi utama (Call to Action) berwarna jelas (contoh: Biru/Hijau).

## Data Requirements
- Tabel `requests` dengan kolom: id, student_id, type, description, status, created_at.

## Acceptance Criteria
- [ ] Klik tombol buat pengajuan memunculkan form/modal.
- [ ] Submit sukses memunculkan notifikasi (toast).