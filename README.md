# paymentqu-cron

Cron trigger gratis untuk PaymentQu (`https://paymentqu.afztech.com`) via GitHub Actions.

- Setiap **5 menit** memanggil `GET /api/cron/poll?key=...` (URL disimpan di Secret `PQ_CRON_URL`).
- Gunanya: settle invoice pending + deteksi crypto + auto-aktif langganan + keep-alive OVO — di Vercel gak ada timer serverless.
- Test manual: tab **Actions → PaymentQu Cron Poll → Run workflow**.
- Catatan: GitHub menonaktifkan workflow terjadwal setelah 60 hari repo gak ada aktivitas commit — kalau berhenti, cukup enable ulang di tab Actions (atau commit apa pun ke repo ini).
