# Teknisk feilsøkingsrapport: Gjenoppretting av låst Z170-server og løsning av DDR4-kompatibilitetsfeil

| Felt | Detaljer |
| :--- | :--- |
| **Rolle** | Systemansvarlig / Egenprosjekt (Hjemmelab & Infrastruktur) |
| **Plattform** | ASUS Z170-P (`BIOS 0601` → `3805`), Intel 6. gen. Skylake |
| **Minne** | Kingston FURY Beast DDR4 (2025 / 16 Gbit tetthet) |
| **Programvare** | Ubuntu Server, Docker |
| **Status** | Løst (Stabil 24/7-drift) |

---

## 1. Sammendrag (TL;DR)

* **Problem:** Kritisk oppstartsfeil (manglende POST, sort skjerm, vifter på 100 %) etter at UEFI BIOS frøs under lagring av minneinnstillinger.
* **Rotårsak:** En kombinasjon av låst minnetrening i NVRAM (MRC) og manglende støtte for moderne 16 Gbit DDR4-brikker på en utdatert 2015-BIOS (`0601`).
* **Løsning:** Tvang frem ny minnetrening via kryssbytte med en eldre DDR4-brikke (*known-good component swap*), oppdaterte BIOS til versjon `3805` og låste minnefrekvensen manuelt til `2133 MHz` for stabil serverdrift.

---

## 2. Hendelsesforløp og feilsøking

### Fase 1: Feilsituasjon (BIOS-frys og manglende POST)
Under konfigurasjon av en selvhostet Ubuntu-server hoppet minnefrekvensen i UEFI BIOS opp til `3600 MHz` (XMP-profil), og brukergrensesnittet frøs før lagringen ble fullført. Ved påfølgende oppstart gjennomførte ikke maskinen POST (*Power-On Self-Test*). Skjermen forble sort, og kabinett-/CPU-vifter gikk på 100 % hastighet.

### Fase 2: Standard feilsøking og begrensninger i AI-støtte
I første fase testet jeg en rekke tiltak basert på standard prosedyrer og feilsøkingsforslag fra AI-verktøy:

* **Nullstilling av CMOS og reststrøm:** Koblet fra strømkabel, tømte reststrøm, kortsluttet `CLRTC`-pinnene og fjernet CR2032-batteriet.
* **Isolering av komponenter:** Koblet fra skjermkort (`GTX 780 Ti`), lagringsenheter og frontpanel-kabler. Testet minnebrikkene enkeltvis i ulike spor (`DIMM_A2` og `DIMM_B2`).
* **Gjenopprettingsforsøk via USB:** Klargjorde en USB-minnepinne med MBR-partisjonstabell og FAT32 via `diskpart` med BIOS-fil (`Z170P.cap`) for *ASUS CrashFree BIOS 3*.

> **Hvorfor disse tiltakene ikke løste feilen:**  
> AI-feilsøkingen antok først at CMOS-tømming eller CrashFree BIOS 3 ville tilbakestille kortet, og pekte deretter mot fysisk defekt RAM, korrupt BIOS-brikke eller behov for å re-seate CPU. I praksis er NVRAM-området for minnetrening (*Memory Reference Code / MRC*) på UEFI-kort lagret ikke-flyktig i BIOS-brikken. Verken batterifjerning eller `CLRTC` slettet den låste tilstanden så lenge de samme brikkene stod i. CrashFree BIOS 3 ble heller ikke utløst fordi selve BIOS-programvaren ikke var korrupt.

### Fase 3: Eget gjennombrudd og rotårsaksanalyse
For å avgjøre om hovedkortet faktisk var defekt, gikk jeg bort fra videre demontering og gjennomførte en målrettet kryssbytte-test (*known-good component swap*):

1. **Tvungen minnetrening:** Jeg tok én eldre, kjent fungerende DDR4-brikke fra min stasjonære gaming-PC og monterte den alene i hovedsporet (`DIMM_A2`) på serveren. Dette tvang minnekontrolleren til å forkaste den låste NVRAM-profilen, kjøre ny minnetrening og boote inn i BIOS.
2. **Identifisering av arkitekturforskjell (16 Gbit vs. 8 Gbit):** Inne i BIOS avdekket jeg at hovedkortet kjørte den originale 2015-versjonen (`0601`). Serverens nye Kingston-brikker (`KF432C18BB2AK2/16-KO`, produsert uke 33 i 2025) benytter moderne 16 Gbit DRAM-tetthet (4 minnebrikker per modul). Intel 6. generasjon Skylake og Z170-brikkesettet var opprinnelig utviklet for eldre 8 Gbit-tetthet og manglet mikrokode/MRC-støtte for 16 Gbit-moduler i 2015-BIOS-en.

### Fase 4: Gjennomført løsning og herding av konfigurasjon
1. **BIOS-oppdatering:** Med gaming-PC-brikken montert brukte jeg *ASUS EZ Flash 3* til å oppdatere hovedkortet fra versjon `0601` (2015) til siste tilgjengelige versjon `3805` (2018).
2. **Konfigurasjon og stabilisering for 24/7-drift:**
   * Låste **DRAM Frequency** til `DDR4-2133MHz` (*Ai Overclock Tuner: Auto*) for å hindre utilsiktet XMP-overklokking.
   * Deaktiverte **Fast Boot** for å sikre fullstendig maskinvare- og minneinitialisering ved hver oppstart.
   * Deaktiverte **Secure Boot** (*OS Type: Other OS* og sletting av PK-nøkkel i NVRAM).
   * Aktiverte **Power On By PCI-E/PCI** for *Wake-on-LAN*.
3. **Verifisering:** Monterte serverens egne Kingston-brikker tilbake, startet maskinen og verifiserte at den gjennomførte minnetrening og bootet stabilt rett inn i Ubuntu Server.

---

## 3. Læringspunkter og kompetanse

* **Kritisk vurdering av AI-støttet feilsøking:** AI-verktøy er nyttige som sparringspartner, men kan låse seg i feil hypoteser (som maskinvaredefekt eller unødvendig demontering) når symptomer overlapper. Praktisk systemforståelse og isolering med kjent fungerende maskinvare var avgjørende for å finne rotårsaken raskt.
* **Lavnivå maskinvare- og firmwarekompetanse:** Erfaring med UEFI/NVRAM-arkitektur, minnetrening (MRC), DRAM-tetthet (8 Gbit vs. 16 Gbit), partisjonering (`diskpart`/MBR/FAT32) og sikker BIOS-flashing.