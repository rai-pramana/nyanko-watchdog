# nyanko-watchdog

Menyalakan server Bedrock `nyanko-survival` kalau platform mematikannya (hibernasi).

- Jadwal: tiap jam (`0 * * * *`). GitHub membulatkan **setiap job ke 1 menit penuh**, jadi
  `*/15` = 96 run/hari = 2.880 menit/bulan dan melewati kuota 2.000 menit (Free, private).
  Tiap jam = 24 run/hari = 720 menit/bulan. Deteksi 5 menit ditangani dashboard, bukan di sini.
- Aksi: `POST /api/tenants/<tenant>/servers/<server>/power` dengan `{"signal":"start"}`.
  Idempoten — tidak berefek kalau server sudah hidup.
- Token disimpan sebagai secret `ALTARE_TOKEN`, tidak pernah ditulis di repo.
- Jeda: set repository variable `WATCHDOG_ENABLED=false` untuk mematikan tanpa mengubah kode.

Cadangan utama tetap dashboard `mcpanel.go.altare.global` (cron 5 menit).
