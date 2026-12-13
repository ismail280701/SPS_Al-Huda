# SPS MASTER FRONTEND

Status: **Release Candidate (RC)**.

Frontend master untuk aplikasi Sistem Pembayaran Santri. Setiap pesantren wajib menggunakan repository/frontend dan project Supabase masing-masing.

## Mulai
1. Baca `documentation/PANDUAN-INSTALASI-MASTER.md` pada paket distribusi.
2. Jalankan `database/SPS_MASTER_INSTALLATION.sql` pada project Supabase baru yang kosong.
3. Buat user Admin dan jalankan `database/SPS_BOOTSTRAP_ADMIN.sql`.
4. Isi `assets/js/supabase-config.js` dengan Project URL dan Publishable Key milik pesantren.
5. Deploy Edge Functions sesuai panduan.
6. Upload isi folder frontend ini ke root repository GitHub Pages.

**Peringatan:** clean-install test pada project Supabase kosong belum dinyatakan lulus. Jangan menganggap paket siap produksi sebelum checklist audit lengkap. Jangan pernah memasukkan Secret Key atau Service Role Key ke frontend.
