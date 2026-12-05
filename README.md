# nyanko-watchdog

Menyalakan server Bedrock `nyanko-survival` kalau platform mematikannya (hibernasi).

- Jadwal: tiap 15 menit (`*/15 * * * *`).
- Aksi: `POST /api/tenants/<tenant>/servers/<server>/power` dengan `{"signal":"start"}`.
  Idempoten — tidak berefek kalau server sudah hidup.
- Token disimpan sebagai secret `ALTARE_TOKEN`, tidak pernah ditulis di repo.
- Jeda: set repository variable `WATCHDOG_ENABLED=false` untuk mematikan tanpa mengubah kode.

Cadangan utama tetap dashboard `mcpanel.go.altare.global` (cron 5 menit).
