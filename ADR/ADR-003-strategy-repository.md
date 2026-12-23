# ADR-003: Strategy untuk aturan verifikasi dan Repository untuk akses data

**Status:** Diusulkan, 21-12-2026; menunggu persetujuan Tim Pengembang Sistem

**Konteks.** Aturan syarat berkas berubah menjelang periode wisuda (wawancara-2); target QA-04: perubahan terlokalisasi pada satu modul, ≤ 4 jam kerja. Akses SQL yang tersebar menyulitkan pengujian dan optimasi (CRN-03).

**Alternatif.** Aturan: if/else di controller; Strategy; konfigurasi di basis data. Akses data: SQL di Model; Repository.

**Keputusan.** Strategy (IAturanVerifikasi dengan satu kelas per jenis berkas) dan Repository (antarmuka dan implementasi MySQL) di lapisan Model.

**Konsekuensi.** Positif: perubahan aturan terlokalisasi, mudah diuji dengan tiruan, SQL terpusat. Negatif: kelas dan lapisan bertambah. **Compliance:** setiap jenis berkas baru hanya menambah satu kelas aturan; tidak ada SQL di controller.

