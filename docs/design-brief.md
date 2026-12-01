# Design Brief: AI Project Planner

## 1. Ringkasan produk

AI Project Planner adalah workspace untuk mengubah ide aplikasi menjadi rencana teknis yang bisa ditinjau dan dijalankan bertahap. Sistem mencakup autentikasi Google, project, plan, klarifikasi AI, pembuatan dan revisi PRD, version history, export Markdown, pemecahan PRD menjadi feature dan task, serta integrasi codebase lokal melalui CLI dan MCP.

Brief ini merangkum kebutuhan visual dan interaksi berdasarkan PRD Fase 1, Addendum 1B, Addendum 1C, Fase 2, dan Fase 3. Audit 2026-09-15 dipakai sebagai catatan kualitas repo, bukan spesifikasi fitur produk.

## 2. Pengguna dan kebutuhan

### Pengguna utama

- Developer solo yang perlu mengubah ide menjadi spesifikasi teknis.
- Developer atau tim kecil yang ingin memecah pekerjaan menjadi task terurut.
- Pengguna coding agent yang ingin memberi konteks PRD dan codebase secara terukur.

### Kebutuhan

- Memahami status project, plan, PRD, feature, dan task dengan cepat.
- Meninjau pertanyaan klarifikasi dan jawaban yang tersimpan setelah reload.
- Membandingkan versi PRD dan menetapkan versi aktif.
- Mengetahui task berikutnya yang aman dikerjakan berdasarkan dependency.
- Mengontrol provider/model AI dan privasi context codebase.
- Membuat dan mencabut personal access token dengan status yang jelas.

## 3. Tujuan desain

1. Menjadikan PRD dan task sebagai artefak utama, bukan dekorasi AI.
2. Menampilkan alur dari ide ke klarifikasi, PRD, feature, task, lalu eksekusi agent.
3. Menjaga konteks teknis mudah disalin, dicari, dan dibaca ulang.
4. Menjelaskan status, error, dependency, dan batas privasi secara langsung.
5. Mendukung desktop untuk kerja mendalam dan mobile untuk pemeriksaan serta aksi ringan.

## 4. Bukan tujuan desain

- Landing page marketing dengan klaim sosial atau statistik.
- Meniru visual produk SaaS tertentu.
- Menampilkan data demo seolah-olah data pengguna nyata.
- Mengirim seluruh codebase tanpa pilihan mode dan penjelasan.
- Menyembunyikan error AI atau database demi tampilan ideal.

## 5. Fitur dan kebutuhan UI berdasarkan PRD

### 5.1 Autentikasi dan dashboard

- Login Google dengan loading dan error yang jelas.
- Dashboard menampilkan project milik pengguna, deskripsi, jumlah plan, dan aksi buat project.
- Empty state menjelaskan fungsi project dan menyediakan aksi `Buat project`.
- Hanya tampilkan navigasi menuju halaman yang benar-benar tersedia.

### 5.2 Project dan plan

- Project overview menampilkan nama/deskripsi project, daftar plan, dan codebase yang terhubung bila ada.
- Buat plan dengan ide awal dalam teks bebas.
- Tampilkan status plan: draft, clarifying, generated, finalized.
- Hindari istilah status yang hanya dibedakan warna; sertakan label teks.

### 5.3 Plan Builder dan klarifikasi

- Desktop memakai split view: chat di kiri, preview PRD di kanan.
- Mobile menumpuk panel dengan kontrol plan dan chat sebelum preview.
- Riwayat chat dimuat dari database saat halaman dibuka.
- Pertanyaan klarifikasi tampil sebagai pilihan kontekstual dengan 2 atau lebih opsi.
- Setelah dipilih, jawaban terpilih tampil sebagai pesan user dan opsi lain tidak dapat dipilih.
- Tampilkan loading saat AI memproses, error dengan retry tanpa menghapus percakapan, dan empty state sebelum chat dimulai.
- Provider dan model per plan tampil di header, dengan penyimpanan perubahan dan feedback.

### 5.4 PRD, revisi, versi, dan export

- PRD ditampilkan sebagai dokumen terstruktur, bukan blok chat panjang.
- Pertahankan hierarki section dari skema PRD: ringkasan, goals, non-goals, requirements, features, user flow, architecture, database schema, API endpoints, page specs, validation, edge cases, SEO, dan metrics bila tersedia.
- Field baru yang tidak ada pada PRD lama tidak menampilkan section kosong.
- Asumsi dipisahkan secara visual dari requirement.
- Revisi menghasilkan versi baru yang immutable.
- Version selector menunjukkan versi aktif, ringkasan perubahan, dan aksi restore yang jelas.
- Export mengunduh Markdown versi aktif dan memberi status sukses/gagal.
- Jangan mengarang target metric atau requirement. Nilai yang belum diketahui diberi label asumsi atau tidak ditampilkan.

### 5.5 Feature dan task breakdown

- Feature list menampilkan nama, description, priority, dan urutan.
- Sediakan generate, edit, hapus, dan reorder sesuai implementasi produk.
- Task board menunjukkan TODO, DOING, BLOCKED, DONE, FAILED.
- Setiap task menampilkan title, description, layer, phase/order, target file, dan dependency.
- Task yang terkunci menjelaskan task dependency yang belum selesai.
- Aksi salin prompt menyalin title, description, targetFile, dan konteks relevan.
- `Ambil task berikutnya` menampilkan hanya task yang seluruh dependency-nya selesai.
- Sediakan loading, empty, error, dan populated states.

### 5.6 Codebase context dan privasi

- Codebase view menampilkan path referensi, framework terdeteksi, sync mode, waktu sync, jumlah file, dan daftar summary.
- Mode Basic menjelaskan bahwa data yang dikirim berupa metadata dan ringkasan, bukan isi penuh file.
- Mode Full menjelaskan bahwa snippet dikirim setelah redaksi secret.
- Status sinkronisasi harus membedakan belum pernah sync, berjalan, berhasil, dan gagal.
- Jangan menampilkan secret, token asli, atau isi yang sudah diredact sebagai nilai nyata.
- Context retrieval menunjukkan file relevan terhadap query, bukan seluruh index.

### 5.7 Settings dan personal access token

- Daftar token menampilkan label, waktu dibuat, waktu terakhir dipakai, dan aksi revoke.
- Token asli hanya ditampilkan saat dibuat jika implementasi mendukungnya; beri instruksi salin dan jangan tampilkan ulang hash sebagai token.
- Form pembuatan token perlu label yang terlihat dan validasi.
- Revoke meminta konfirmasi dan memberi feedback.
- Informasi konfigurasi CLI/MCP memakai blok kode yang dapat disalin dengan label tujuan.

## 6. Struktur navigasi produk

Navigasi utama yang relevan:

- Dashboard
- Project aktif dan plan di dalamnya
- Settings

Navigasi konteks halaman:

- Project overview
- Plan Builder
- Feature/task view
- Codebase context

Jangan membuat item navigasi untuk halaman yang belum ada atau belum memiliki tujuan nyata.

## 7. Bahasa dan konten

- Bahasa UI: Indonesia.
- Nama API, command, model, field, status teknis, dan path file tetap dalam bentuk aslinya.
- Label aksi menyebut hasil yang akan terjadi.
- Pesan error menjelaskan kondisi dan tindakan berikutnya.
- Tidak ada statistik, testimonial, customer logo, atau security claim buatan.
- Gunakan kata `asumsi` untuk detail yang AI simpulkan tetapi belum dikonfirmasi.

## 8. Visual direction

Lihat `../DESIGN.md` untuk token dan prinsip visual. Ringkasannya:

- Karakter: jelas, dapat dilacak, siap dieksekusi.
- Palet: ink, warm paper, slate, amber sebagai aksen tindakan.
- Typography: `Fraunces` untuk judul dan heading, `Space Grotesk` bold untuk nama app dan brand, `Public Sans` untuk teks biasa dan form, `JetBrains Mono` untuk kode, path, API route, JSON, dan CLI.
- ENERGY 2 / RHYTHM 2 / MOTION 1.
- Layout mengikuti kebutuhan data: split view pada Plan Builder, daftar project pada dashboard, board/list task untuk eksekusi.
- Tidak memakai gradient dekoratif, glow, grid background, ilustrasi generik, atau animasi tanpa tujuan.

## 9. Aksesibilitas dan responsivitas

- Semua aksi dapat digunakan dengan keyboard, memiliki focus indicator, dan nama aksesibel.
- Dialog dapat ditutup dengan Escape.
- Target sentuh minimal 44px.
- Status tidak dikomunikasikan dengan warna saja.
- Tabel dan board harus tetap terbaca pada layar sempit tanpa overflow tingkat halaman.
- Hormati `prefers-reduced-motion`.
- Form memiliki label yang terlihat dan error terhubung ke field terkait.

## 10. Kriteria penerimaan desain

- Pengguna dapat melihat lokasi mereka dalam alur ide → PRD → feature → task.
- Data kosong, loading, error, dan sukses memiliki desain yang berbeda dan informatif.
- PRD versi lama tetap terbaca walau field addendum belum tersedia.
- Dependency task dan privasi codebase dapat dipahami tanpa mengandalkan warna.
- Setiap tombol/link memiliki hasil nyata.
- Tidak ada data contoh yang tampak seperti data pengguna riil.
- Desktop dan mobile mendukung tugas inti tanpa horizontal overflow.
- Visual tetap konsisten dengan `DESIGN.md`.

## 11. Prioritas saat implementasi

1. Kebenaran data, akses, dan status workflow.
2. Keterbacaan PRD dan task.
3. Feedback untuk proses AI, database, dan sinkronisasi.
4. Aksesibilitas dan responsivitas.
5. Dekorasi visual hanya jika mendukung hierarki atau identitas.
