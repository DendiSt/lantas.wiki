# 14. API Specification

> **Catatan Arsitektur:** Prototipe MVP LANTAS sangat bergantung pada ekosistem Next.js Server Actions. Sebagian besar operasi interaksi data akan langsung dieksekusi di sisi server (Server-side rendering) tanpa memanggil fetch API secara eksplisit dari client. 
> Namun, jika dibutuhkan API terpisah (misalnya untuk integrasi perangkat eksternal ke depannya), berikut adalah strukturnya.

## Base URL
`/api`

## Endpoints

### GET /api/requests
**Purpose:** Mengambil seluruh daftar pengajuan izin (Untuk dashboard admin).

**Response:**
```json
{
  "data": [
    {
      "id": "req-123",
      "studentName": "Faiz",
      "type": "PULANG",
      "status": "PENDING",
      "createdAt": "2026-08-19T10:00:00Z"
    }
  ]
}
```

### POST /api/requests
**Purpose:** Membuat entri perizinan baru oleh siswa.

**Request:**
```json
{
  "studentId": "usr-999",
  "type": "SAKIT",
  "reason": "Sakit perut sejak jam pertama"
}
```

**Response:**
```json
{
  "data": {
    "id": "req-124",
    "status": "PENDING"
  }
}
```

### PATCH /api/requests/[id]
**Purpose:** Mengubah status pengajuan (Approve/Reject) oleh Admin.

**Request:**
```json
{
  "status": "APPROVED"
}
```

## Error Handling
| Status | Meaning |
|---|---|
| 400 | Bad Request (Form tidak lengkap) |
| 401 | Unauthorized (Tidak login) |
| 403 | Forbidden (Siswa mencoba akses route Admin) |
| 404 | Not Found (Pengajuan tidak ditemukan) |
| 500 | Server Error (Database gagal terhubung) |