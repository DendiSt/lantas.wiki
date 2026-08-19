# 13. Data Model

## Entities

### User (Pengguna Sistem)
| Field | Type | Required | Notes |
|---|---|---|---|
| id | String (UUID) | Yes | Primary Key |
| name | String | Yes | Nama Lengkap |
| role | String | Yes | Enum: 'STUDENT', 'ADMIN' |
| classId | String | No | Hanya untuk STUDENT (contoh: 'XII RPL 1') |

### Request (Pengajuan Izin)
| Field | Type | Required | Notes |
|---|---|---|---|
| id | String (UUID) | Yes | Primary Key |
| studentId | String | Yes | Foreign Key ke tabel User |
| type | String | Yes | Enum: 'SAKIT', 'PULANG', 'LAINNYA' |
| reason | String | Yes | Keterangan lengkap pengajuan |
| status | String | Yes | Enum: 'PENDING', 'APPROVED', 'REJECTED' (Default: PENDING) |
| createdAt | DateTime | Yes | Waktu pengajuan dibuat |
| updatedAt | DateTime | Yes | Waktu admin mengubah status |

## Relationships

```text
User (Role: STUDENT)
 └── Request (One-to-Many: Satu siswa dapat memiliki banyak riwayat pengajuan izin)
```

## Database Rules
- Jika `User` dihapus, maka seluruh data `Request` miliknya ikut terhapus (Cascade Delete).
- Data di kolom `status` hanya bisa diubah oleh pengguna dengan role `ADMIN`.

## Notes
Model dibentuk sangat sederhana (flat) untuk MVP. Relasi kompleks seperti guru wali kelas dan data presensi harian sengaja belum dimasukkan agar pengembangan bisa cepat diselesaikan.