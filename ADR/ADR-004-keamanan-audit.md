# ADR-004: Kontrol akses berlapis, dokumen terlindungi, dan audit lewat Observer

**Status:** Diusulkan, 21-12-2026; menunggu persetujuan Tim Pengembang Sistem

**Konteks.** QA-03 menuntut 100% akses tanpa hak ditolak dan audit tercatat < 1 detik; UC-06 dan CON-04 menuntut RBAC; CRN-01 dan CRN-06 menuntut audit dan notifikasi.

**Alternatif.** Pemeriksaan per halaman; AuthFilter terpusat; JWT dengan gateway. Dokumen di web-root atau di luar web-root. Audit dan notifikasi dipanggil langsung, lewat Observer, atau lewat message broker.

**Keputusan.** AuthFilter terpusat (sesi, RBAC empat peran, cek kepemilikan NIM); dokumen di luar web-root dengan nama acak dan diunduh lewat controller; Observer menyalurkan event StatusBerkasBerubah ke AuditLogListener (tabel audit_logs) dan NotifikasiListener.

**Konsekuensi.** Positif: satu titik penegakan, audit konsisten, Model tidak terikat audit atau email. Negatif: pemeriksaan dan INSERT tambahan per request. **Compliance:** router menolak route tanpa filter; uji lintas peran dengan Postman dan OWASP ZAP; cek audit_logs.

