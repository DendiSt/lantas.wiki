# 11. Design Guidelines

## Design Principles
1. Simple: Desain to-the-point, tanpa elemen dekoratif berlebihan.
2. Clear: Aksi utama (tombol form, status) terlihat jelas.
3. Consistent: Menggunakan palet warna dan komponen yang seragam di seluruh halaman.
4. Accessible: Kontras warna memenuhi standar, nyaman dibaca di layar HP.

## UI Library
- shadcn/ui

## Styling
- Tailwind CSS

## Icons
- Lucide Icons

## Typography
Menggunakan font default sans-serif (Inter/Geist) dari Next.js/Tailwind.
- Heading 1: Text-2xl, Bold
- Body: Text-base, Regular
- Small/Caption: Text-sm, Text-muted-foreground

## Spacing
Mengikuti sistem 4-point grid dari Tailwind CSS (p-2, p-4, p-6, m-4, gap-4).

## Components
- Button (Primary, Secondary, Destructive)
- Card (Untuk membungkus layout dashboard)
- Table (Untuk daftar pengajuan di admin)
- Badge (Untuk indikator status: Pending, Approved, Rejected)
- Modal / Dialog (Untuk pop-up form pengajuan)

## States
Every interactive component should consider:
- Default: Kondisi standar komponen.
- Hover: Perubahan warna saat kursor berada di atas elemen.
- Focus: Ring outline saat diakses via keyboard.
- Loading: Menampilkan spinner/skeleton saat proses submit data.
- Empty: Ilustrasi "Tidak ada data" saat tabel riwayat kosong.
- Error: Outline merah dan pesan validasi jika form tidak lengkap.
- Success: Notifikasi hijau (Toast) saat aksi berhasil.