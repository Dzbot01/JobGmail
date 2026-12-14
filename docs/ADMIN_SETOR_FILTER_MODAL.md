# Admin: Modal Filter & Pencarian di Halaman Setor

Tanggal: 2026-12-14 · Branch: `arena/5f8fc986-jobgmail`

## Kebutuhan
Halaman **Setor** admin panel menyediakan filter status untuk melihat setoran Pending, Review, Paid, dan Ditolak. Ditambahkan pencarian data tertentu dan digabungkan dengan filter status dalam satu card/modal.

## Implementasi
| Area | File | Perubahan |
|---|---|---|
| Card Filter & Cari | `src/components/admin/AdminPanel.tsx` | Tombol **Filter & Cari** di samping judul membuka satu modal yang memuat input pencarian serta checkbox multi-pilih per status — Pending (`process`), Review (`review`), Paid (`paid`), Ditolak (`rejected`) — dengan ikon, deskripsi, dan jumlah data. Pencarian mencocokkan email setoran, nama/email pengirim, password, ID, dan label status. Modal mengikuti pola aplikasi (backdrop blur, bottom-sheet mobile, `role="dialog"`) dan dapat ditutup lewat backdrop, X, atau Escape. |
| Daftar data | `src/components/admin/AdminPanel.tsx` | Daftar difilter berdasarkan status dan query pencarian, lalu diurutkan terbaru (`timestamp` desc). Default status tetap Pending + Review, pencarian kosong. |
| Terapkan & reset | `src/components/admin/AdminPanel.tsx` | Draft query dan status diterapkan bersamaan melalui **Terapkan Filter**; menutup modal membatalkan perubahan draft. Reset mengembalikan status default dan mengosongkan pencarian. |
| Indikator dan empty state | `src/components/admin/AdminPanel.tsx` | Badge tombol menandai filter/pencarian aktif. Chip menampilkan status kustom dan query aktif. Subjudul menampilkan jumlah hasil dari total data; empty state membedakan hasil pencarian kosong dari status tanpa data. |
| Kartu Paid/Ditolak | `src/components/admin/AdminPanel.tsx` | Paid menampilkan "Sudah dibayar · tanggal", Ditolak menampilkan "Ditolak · alasan". Tombol aksi tetap hanya untuk Pending/Review. Baris "Disetor" memakai format WIB. |

## Keputusan
- Multi-pilih checkbox menjaga perilaku default lama (Pending + Review) sekaligus memungkinkan kombinasi status lain.
- Ditolak tersedia sebagai opsi keempat, default tidak terpilih.
- Pencarian dan filter status tinggal dalam satu modal dan diterapkan bersama.
- Tidak ada perubahan skema/database: semua data status sudah tersedia dalam `submissions` dari riwayat pengguna.

## Validasi
- `npm run build` berhasil.
- `npx tsc --noEmit` diuji; bandingkan dengan baseline yang sebelumnya memiliki 26 error, tanpa error baru di `AdminPanel.tsx`.
