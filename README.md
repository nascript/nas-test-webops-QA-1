# nas-test-webops-QA-1

Fixture repo buat tes integrasi deploy on-premise webops: **single-service app**,
cuma punya `Dockerfile` di root, sengaja **tanpa** `docker-compose.yml`.

Dipakai buat validasi fallback "baca Dockerfile langsung" di `deployTrigger.js`
waktu nggak ketemu compose file sama sekali.
