# nyanko-watchdog

Menyalakan server Bedrock `nyanko-survival` kalau platform mematikannya (hibernasi).

- Jadwal: **self-chain**, bukan `schedule:`. Scheduler GitHub tidak pernah mengirim event
  untuk repo ini (0 run terjadwal dalam 5+ jam; Actions operational, workflow `active`).
  Jadi tiap run memanggil run berikutnya lewat API setelah jeda 200 detik — siklus ~3,5 menit.
  `schedule: */10` tetap ada sebagai jaring kalau scheduler mulai bekerja (idempoten).
- Matikan rantai: repository variable `SELFCHAIN=false` (atau `WATCHDOG_ENABLED=false`).
- Aksi: `POST /api/tenants/<tenant>/servers/<server>/power` dengan `{"signal":"start"}`.
  Idempoten — tidak berefek kalau server sudah hidup.
- Token disimpan sebagai secret `ALTARE_TOKEN`, tidak pernah ditulis di repo.
- Jeda: set repository variable `WATCHDOG_ENABLED=false` untuk mematikan tanpa mengubah kode.

Cadangan utama tetap dashboard `mcpanel.go.altare.global` (cron 5 menit).
