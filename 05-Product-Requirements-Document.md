# 05. Product Requirements Document

## Background
Mengotomatisasi birokrasi manual yang menghabiskan waktu siswa dan staf administrasi sekolah.

## Objective
Membangun web portal LANTAS (Layanan Terpadu Administrasi Sekolah) MVP.

## Target User
Siswa (Pemohon) dan Staf TU (Admin Approval).

## User Needs
1. Pengajuan izin instan via mobile.
2. Manajemen status persetujuan terpusat untuk TU.

## Functional Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Siswa dapat mengajukan form perizinan baru. | Must |
| FR-002 | Siswa dapat melihat riwayat dan status pengajuannya. | Must |
| FR-003 | Admin TU dapat melihat daftar pengajuan masuk. | Must |
| FR-004 | Admin TU dapat mengubah status pengajuan (Approve/Reject). | Must |

## Non-Functional Requirements
- Performance: Halaman termuat di bawah 2 detik.
- Accessibility: UI Dashboard Siswa harus Mobile-Responsive.

## MVP Requirements
Fokus pada FR-001 hingga FR-004. Autentikasi kompleks bisa dikesampingkan sementara (hardcoded login untuk testing).

## Acceptance Criteria
Pengguna siswa bisa membuat entri izin yang langsung muncul di tabel dashboard admin.