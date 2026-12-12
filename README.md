# labosan-radar-proxy

Posrednik za radar opoziva na labosan.eu. HAPIH-ov poslužitelj odbija veze s Cloudflarea (greška 525),
pa ovaj GitHub Actions workflow svaka 3 sata dohvati RSS opoziva s hapih.hr i pošalje ga na
`POST /api/radar-ingest` (Pages Function u projektu labosan-eu), koja nove opozive upiše u D1.

- Tajna `RADAR_INGEST_TOKEN` (GitHub secret) mora biti ista kao Pages secret istog imena.
- Varijabla `RADAR_TARGET` = puna adresa endpointa, npr. `https://labosan.eu/api/radar-ingest`.
- Ručno pokretanje: Actions → Radar opoziva → Run workflow.
