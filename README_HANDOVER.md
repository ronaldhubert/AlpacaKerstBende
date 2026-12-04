# Handover Document — Kerst Alpaca Bende (v7)

## 1. Overzicht & Architectuur
De **Kerst Alpaca Bende** is een volledig zelfstandige **single-file Progressive/Web App** (`kerst-alpaca-bende-v7.html`) zonder externe libraries, frameworks of backend-servers. Alle HTML, CSS, JavaScript, SVG-illustraties, Web Audio-synthesizers en Base64-gecodeerde MP3-audiobestanden zitten in één enkel bestand.

### Bestanden in dit handover-pakket
* `kerst-alpaca-bende-v7.html` — De complete, actuele productie-app (incl. ingebouwde audio).
* `fart1.mp3`, `fart2.mp3`, `fart3.mp3` — De 3 bron-audiobestanden (reeds als Base64 Data-URI ingebakken in `CUSTOM_FART_DATA_URIS`).
* `README_HANDOVER.md` — Deze technische overdrachtsdocumentatie.

---

## 2. Up-to-date Feature Set (v7)

### A. Vaste Deelnemersgroep & Platte Datastructuur (`DEFAULT_FLAT_ROWS`)
* **9 vaste familieleden** in één platte JSON-array (`STORAGE_KEY = "kerst_alpaca_bende_flat_v5"`):
  1. `ome Marco` (`p1`) — bril, muts, groene sjaal (`beheerder: "nee"`)
  2. `tante Saskia` (`p2`) — kerstmuts, rode sjaal (`beheerder: "nee"`)
  3. `Julia` (`p3`) — rendiergewei, gele sjaal (`beheerder: "nee"`)
  4. `Sem` (`p4`) — donkerbruine vacht, muts (`beheerder: "nee"`)
  5. `Thijs` (`p5`) — kerstmuts, groene sjaal (`beheerder: "nee"`)
  6. `Iris` (`p6`) — rendiergewei, blauwe sjaal (`beheerder: "nee"`)
  7. `oma Mary` (`p7`) — bril, kerstmuts (`beheerder: "nee"`)
  8. `ome Ronald` (`p8`) — bril, muts (`beheerder: "ja"`)
  9. `tante Daniëlle` (`p9`) — kerstmuts, groene sjaal (`beheerder: "nee"`)
* **Velden per rij:** `id`, `groepsnaam`, `naam`, `bijnaam` (oneliner), `beheerder` (`"ja"` / `"nee"`), `geheime_code`, `getrokken_id`, `wensen` (array), `ballonnetje` (string), `score` (number), `avatar` (object).

### B. Rolgebaseerde Toegang & Strikte Privacy (`#k=...&d=...`)
* **Alleen ome Ronald** (`beheerder: "ja"`) ziet bovenaan de schakelaar tussen **🛠️ Beheermodus** en **🎄 Gebruikersmodus**:
  * **Beheermodus:** Eenmalige gesloten-kring loting (`drawLotsOnce()` via Hamiltoniaanse cyclus, zodat iedereen 1 persoon trekt en door 1 persoon getrokken wordt) + per deelnemer een directe WhatsApp-deelknop (`wa.me`) en kopieerknop voor hun persoonlijke link. De beheerder ziet *niet* wie wie heeft getrokken.
  * **Gebruikersmodus:** Identiek aan de weergave voor de overige 8 deelnemers: een vergrendelde/onthulbare kaart voor het eigen getrokken lootje (inclusief diens verlanglijstje) en het beheer van het eigen verlanglijstje.
* **Standalone Link-Snapshot (`d` parameter):** Bij het genereren van een persoonlijke link (`buildPersonalShareUrl`) wordt een Base64-snapshot meegestuurd met het getrokken lootje (naam, bijnaam, wensen, avatar) en de actuele tekstballonnetjes, zodat de link ook op een ander apparaat/browser direct werkt zonder centrale database.

### C. Geanimeerde Tekenfilm-Arreslee & Tekstballonnetjes
* **Continue Winterparade (`renderSleighOverviewCard`):** Een doorlopende animatie met een galopperend tekenfilm-rendier (`Rudolph`), de Kerstman in de voorste slee en alle 9 familieleden in eigen gebogen tekenfilm-sleekarretjes met krullende gouden glijders en sneeuwrand. Pauzeert bij aanraken/hoveren.
* **Interactieve Tekstballonnetjes (`renderBubbleComposerCard`):** Deelnemers kunnen voor elk familielid (via keuzemenu of door op een karretje in de arreslee te klikken) een korte tekst (`maxlength="65"`) plaatsen. Alleen de laatste tekst wordt bewaard in `target.ballonnetje` en zweeft direct in een wit tekenfilm-tekstballonnetje boven het karretje.

### D. 8-Bit Nintendo Kerst-Jukebox
* **Automatische Web Audio Chiptune Synthesizer:** Start automatisch (en gegarandeerd bij de eerste interactie), met square-wave melodie en triangle-wave baslijn.
* **4 uitgebreide kerstnummers** op rustig tempo: *Jingle Bells (8-Bit)*, *We Wish You a Merry Xmas*, *Deck the Halls (NES)* en *O Denneboom (Alpaca Mix)*, inclusief *Volgend nummer*-knop (`⏭️`) en *Geluid aan/uit*-knop.

### E. 30-Seconden Kerst-Alpaca Knalspel
* **Start uitsluitend op verzoek** (`▶ Start spel (30 sec)`) en loopt exact 30 seconden.
* **Invoer-vergrendeling (`applyGameLockState`):** Tijdens de 30 seconden zijn alle verlanglijst- en tekstballon-invoervelden en verwijderknoppen tijdelijk vergrendeld.
* **Automatische Speler-koppeling & Score-opslag:** Gekoppeld aan `currentUser`; nieuw persoonlijk record wordt na afloop automatisch opgeslagen in `currentUser.score` en getoond op de **Ranglijst**.
* **4 Alpaca-types:**
  * Gewone Kerst-Alpaca (`🎁`): **+10 punten**
  * Kerstkransjes-Bakker (`👨‍🍳`, spuwt kransjes `🥨`): **+25 punten**
  * **Poepende Bonus-Alpaca (`💩 +50!`)**: **+50 punten**, laat `💩` en `💨` achter en speelt willekeurig een van de 3 ingebouwde echte MP3-scheetgeluiden (`fart1.mp3` t/m `fart3.mp3`) af.
  * **Dronken Glühwein-Alpaca (`🍷 SLOW-MO!`)**: Verschijnt gegarandeerd **1x per speelronde** (tussen seconde 23 en 11), waggelt met een scheve kerstmuts en glas glühwein, geeft **+40 punten** en activeert **5 seconden slow-motion** (`speedFactor = 0.38`) voor alle alpaca's in beeld.

---

## 3. Verder werken op een andere PC
1. Download `kerst-alpaca-bende-handover.zip` en pak het uit (of gebruik direct `kerst-alpaca-bende-v7.html`).
2. Open `kerst-alpaca-bende-v7.html` in een editor (bijv. VS Code) of direct in Chrome/Edge/Safari.
3. **Belangrijk bij lokaal testen:** Omdat gegevens in `localStorage` per browser/domein worden opgeslagen, begin je op een nieuwe PC met een schone loting (als `ome Ronald`).
4. **Online zetten voor de familie:** Sleep `kerst-alpaca-bende-v7.html` (hernoemd naar `index.html`) naar bijv. **Netlify Drop** of **GitHub Pages**, trek eenmalig de lootjes in Beheermodus en deel de persoonlijke WhatsApp-links.
