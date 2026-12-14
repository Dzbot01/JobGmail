# Admin: Modal Filter Status di Halaman Setor

Tanggal: 2026-12-14 · Branch: `arena/5f8fc986-jobgmail`

## Kebutuhan
Pada halaman **Setor** admin panel, data tugas hanya menampilkan yang masih menunggu diproses (pending + review). Data berstatus **paid** tidak bisa dilihat/difilter dari halaman ini. Ditambahkan **modal filter status** agar admin bisa menampilkan data tugas per status: **Pending, Review, Paid** (plus Ditolak).

## Implementasi
| Area | File | Perubahan |
|---|---|---|
| Halaman Setor | `src/components/admin/AdminPanel.tsx` | Tombol **Filter** (ikon `SlidersHorizontal`) di samping judul "Data Setoran User" membuka modal filter. Modal berisi checkbox multi-pilih per status — Pending (`process`), Review (`review`), Paid (`paid`), Ditolak (`rejected`) — masing-masing dengan ikon, deskripsi, dan jumlah data. Tombol **Reset** (kembali ke default) & **Terapkan Filter (n)**; tombol Terapkan nonaktif bila tidak ada status dipilih. Modal mengikuti pola modal yang sudah ada (`fixed inset-0 z-[2000] bg-black/60 backdrop-blur-sm`, bottom-sheet di mobile, `role="dialog"`), bisa ditutup lewat backdrop, tombol X, atau tombol Escape. |
| Daftar data | `src/components/admin/AdminPanel.tsx` | Daftar kini memakai `visibleSubmissions` = semua `submissions` yang statusnya terpilih (sebelumnya hanya pending). Default filter = Pending + Review sehingga tampilan awal tidak berubah. Urutan: terbaru dulu (`timestamp` desc). |
| Indikator filter aktif | `src/components/admin/AdminPanel.tsx` | Bila filter di luar default: badge jumlah status di tombol Filter + chip status aktif berwarna + tombol Reset. Sub-judul menampilkan "N data ditampilkan dari M total". Empty state menyesuaikan (teks lama untuk default, teks + tombol Reset Filter untuk filter kustom). |
| Kartu Paid/Ditolak | `src/components/admin/AdminPanel.tsx` | Kartu berstatus final tidak lagi kosong di bagian bawah: Paid menampilkan "Sudah dibayar · tanggal" (`paidAt`), Ditolak menampilkan "Ditolak · alasan" (`reason`). Tombol aksi (Review/Set Paid/Tolak) tetap hanya untuk pending/review. Ditambah baris "Disetor" (`timestamp`, format WIB) di kotak info kartu. |

## Keputusan (ADR ringkas)
- **Multi-pilih (checkbox), bukan single-select**: default lama adalah kombinasi Pending + Review; multi-pilih mempertahankan perilaku itu sekaligus memungkinkan kombinasi lain (mis. hanya Paid, atau Pending + Review + Paid).
- **Ditolak ikut dimasukkan** sebagai opsi ke-4 (default tidak terpilih) agar filter status lengkap dan "semua status" tidak ambigu.
- **Tanpa perubahan skema/migrasi**: `submissions` yang diterima AdminPanel sudah memuat semua status dari `history` semua user; filter dilakukan di klien.
- **Draft + Terapkan**: perubahan di modal tidak langsung mengubah daftar sampai "Terapkan Filter" ditekan; menutup modal (backdrop/X/Escape) membatalkan perubahan.

## Validasi
- `tsc --noEmit`: 26 error, sama dengan baseline (tidak bertambah, tidak ada error di `AdminPanel.tsx`).
- `vite build` sukses.
