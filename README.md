# 🦙🎄 De Biermannen en Hubert's Kerst Alpaca Bende

Een zelfstandige single-file web-app voor het trekken van kerstlootjes met de familie, inclusief geanimeerde tekenfilm-arreslee, interactieve tekstballonnetjes, 8-bit Nintendo kerst-jukebox en het 30-seconden Kerst-Alpaca Knalspel.

## ✨ Belangrijkste functies
- **Supabase Cloud-database:** Verlanglijstjes, tekstballonnetjes, ranglijstscores en de eenmalige loting worden live opgeslagen en tussen alle familieleden gesynchroniseerd.
- **Eenmalige gesloten-kring loting** (Hamiltoniaanse cyclus in Postgres) met strikte privacy: geheime codes en getrokken lootjes staan in een afgeschermd `private`-schema en zelfs de beheerder ziet niet wie wie heeft getrokken.
- **Persoonlijke deel-links (`#k=...`)** met directe WhatsApp-deelknop — geen wachtwoorden nodig en de code wordt automatisch onthouden op het eigen apparaat.
- **Geanimeerde arreslee & tekstballonnetjes** voor alle 9 familieleden.
- **8-bit kerst-jukebox** (Web Audio API chiptune synthesizer met 4 kerstnummers).
- **30-seconden Kerst-Alpaca Knalspel** met gedeelde familieranglijst, slow-motion Glühwein-Alpaca en ingebouwde geluidseffecten.

## 🚀 Online gebruik (GitHub Pages + Supabase)
Live app: **https://ronaldhubert.github.io/AlpacaKerstBende/**

De app draait direct vanuit `index.html` (zonder build-stap of externe JS-libraries) en praat veilig via RPC's met Supabase.

1. Open jouw persoonlijke beheerder-link (`#k=...`) als `ome Ronald`.
2. Klik in **🛠️ Beheermodus** eenmalig op **🎲 Trek eenmalig de lootjes!**.
3. Deel per deelnemer hun persoonlijke link via **💬 Deel lootjes-link via WhatsApp** of kopieer de link.

## 📁 Projectbestanden
- `index.html` — Productieversie van de web-app (voor GitHub Pages / hosting).
- `kerst-alpaca-bende-v7.html` — Originele handover-bronversie (v7).
- `fart1.mp3`, `fart2.mp3`, `fart3.mp3` — Bron-audiobestanden (reeds als Base64 ingebakken in `index.html`).
- `README_HANDOVER.md` — Volledige technische overdrachtsdocumentatie.
