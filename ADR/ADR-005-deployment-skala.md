# ADR-005: Penskalaan horizontal ringan, replika basis data, antrean, dan adapter SIAKAD

**Status:** Diusulkan, 21-12-2026; menunggu persetujuan Tim Pengembang Sistem dan konfirmasi Tim IT

**Konteks.** QA-01 (2.000 pengguna serentak, P95 < 3 detik) dan QA-02 (uptime 99,5% per 14 hari, MTTR < 15 menit); CON-06 (ketergantungan data SIAKAD); CRN-04 (backup).

**Alternatif.** Satu server lebih besar; load balancer dan dua node; autoscaling Kubernetes. Satu MySQL; primary dan replika; klaster multi-primary. SIAKAD dibaca langsung atau lewat adapter. Private cloud atau public cloud.

**Keputusan.** Load balancer dan dua node PHP-FPM stateless (sesi di basis data), MySQL primary dan replika dengan indeks dan connection pool, penyimpanan berkas bersama, antrean tugas dengan worker, SiakadAdapter baca-saja, di private cloud IaaS kampus (asumsi).

**Konsekuensi.** Positif: node mati tidak menghentikan layanan, baca dan laporan terpisah, request tidak menunggu SMTP. Negatif: deployment lebih kompleks, replikasi asinkron, failover manual, load balancer tunggal. **Compliance:** uji beban 2.000 pengguna, uji matikan node, latihan promosi replika, uji restore backup.

