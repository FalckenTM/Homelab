# Teknisk arkitekturrapport: Lokal og energieffektiv AI-plattform (Server + GPU-node)

| Felt | Detaljer |
| :--- | :--- |
| **Rolle** | Systemansvarlig / Arkitekt (Hjemmelab & Infrastruktur) |
| **Frontend / Kontrollnode** | Dedikert Ubuntu Server (24/7-drift), Docker, Portainer, Open WebUI |
| **Compute-node (GPU)** | Hoved- / Gaming-PC (on-demand AI-inferens via LM Studio / Ollama) |
| **Nettverk & Sikkerhet** | Tailscale (Mesh VPN), Wake-on-LAN (WoL), strenge AI-guardrails |
| **Strømovervåking** | TP-Link Tapo P115 (sanntids effekt- og forbruksmåling) |
| **Status** | Operativ i produksjon (hjemmelab) |

## 1. Sammendrag (TL;DR)

* **Mål:** Etablere en privat, lokal AI-tjeneste tilgjengelig overalt, med sterk kontroll på sikkerhet og uten høye strømkostnader fra en kraftig GPU-rigg som står på døgnet rundt.
* **Arkitekturvalg:** Bevisst arbeidsfordeling mellom to noder. En strømgjerrig Ubuntu-server kjører 24/7 som kontroll- og webnode (**Open WebUI**), overvåket av en **Tapo P115** smartplugg for faktisk watt-måling. Hoved-PC-en vekkes kun via **Wake-on-LAN (WoL)** når tung AI-beregning trengs.
* **Sikkerhet & Guardrails:** AI-løsningene holdes bevisst avgrenset fra vertsoperativsystemet uten fri skrivetilgang til lokale filer, for å redusere risikoen for feil eller utilsiktede endringer.
* **Resultat:** En sikker, målbar og energieffektiv AI-plattform med fjernstyring over **Tailscale**, som kombinerer lav tomgangsstrøm med høy lokal ytelse.

## 2. Bakgrunn og arkitekturplanlegging

En vanlig utfordring ved selvhosting av store språkmodeller (LLM) er balansen mellom **ytelse**, **tilgjengelighet** og **strømforbruk**. En kraftig arbeidsstasjon/gaming-PC med dedikert skjermkort gir nødvendig VRAM og regnekraft, men trekker unødvendig mye strøm og lager støy hvis den skal stå på døgnet rundt kun for å serve et webgrensesnitt.

For å løse dette planla jeg en **todelt arkitektur** der arbeidsoppgavene er delt etter maskinvarens styrker, supplert med maskinvarebasert strømmåling:

```text
[ Klient (Mobil / Laptop) ]
            │
            ▼ (Kryptert via Tailscale VPN)
┌─────────────────────────────────────────┐
│  Node 1: Ubuntu Server (Alltid på 24/7) │ ◄── [ TP-Link Tapo P115 ]
│  • Docker / Portainer (Isolert miljø)   │     (Måler faktisk wattforbruk)
│  • Open WebUI (Brukerflate & historikk) │
│  • Wake-on-LAN (Styrer oppstart)        │
└───────────────────┬─────────────────────┘
                    │  (1) Magic Packet (WoL) ved behov
                    │  (2) API-kall (LLM-inferens)
                    ▼
┌─────────────────────────────────────────┐
│  Node 2: Hoved- / Gaming-PC (On-demand) │
│  • GPU-akselerert AI-motor              │
│    (LM Studio / Ollama)                 │
│  • Går i dvale / av når den ikke brukes │
└─────────────────────────────────────────┘
```

## 3. Arbeidsfordeling mellom nodene

### Node 1: Ubuntu Server (`nine1nine`) – Kontroll & Frontend

Serveren fungerer som «hjernen» i infrastrukturen og er optimalisert for stabil, støysvak 24/7-drift:

* **Containerisering:** Alle tjenester kjøres isolert i **Docker** og administreres visuelt via **Portainer** for enkel oppdatering, loggføring og feilsøking.
* **Open WebUI:** Hoster selve chat-grensesnittet, brukerinnstillinger og samtalehistorikk. Dette er alltid tilgjengelig selv når compute-noden er avslått.
* **Wake-on-LAN-kontroller:** Serveren er konfigurert med tilgang til å sende *Magic Packets* på lokalnettet for å vekke hoved-PC-en eksternt når jeg trenger tilgang til AI-modellene.

### Node 2: Hoved- / Gaming-PC – GPU Compute

Hoved-PC-en brukes kun som en ren beregningsnode (*inference engine*) når det faktisk sendes spørringer:

* **Tung prosessering:** Kjører lokale LLM-modeller med full GPU-akselerasjon (via LM Studio / Ollama) og eksponerer et internt API mot serveren.
* **Strømsparing:** Når PC-en ikke brukes til AI eller spilling, slås den av eller settes i hvilemodus. Man mister ikke chat-historikk eller tilgang til grensesnittet, siden dette ligger trygt på serveren.

## 4. Strømovervåking og ressursoptimalisering

For å gå fra antakelser til faktiske tall på driftseffektivitet, har jeg tatt i bruk en **TP-Link Tapo P115** smartplugg med innebygd energimåling på serveren:

* **Faktisk wattforbruk:** Gir kontinuerlig oversikt over tomgangsforbruk, last ved container-oppdateringer og totalt kWh-forbruk over tid.
* **Datadrevet vurdering:** Gjør det mulig å verifisere at 24/7-driften av Ubuntu-serveren faktisk er lønnsom sammenlignet med å la arbeidsstasjonen stå på, og fange opp eventuelle unormale strømtopper (f.eks. prosesser som henger).

## 5. Sikkerhet, nettverk og AI-guardrails

### Kritisk tilnærming til AI-tilgang (Guardrails)

Selv om lokale AI-agenter og verktøy med filsystem- eller terminaltilgang blir stadig mer populære, er jeg bevisst kritisk til å gi språkmodeller fri skrivetilgang hvor som helst på PC-en eller serveren:

* **Prinsippet om minste privilegium (*Least Privilege*):** AI-modeller skal som hovedregel fungere som rådgivere og verktøy – ikke som autonome aktører med uhindret tilgang til å endre eller slette systemfiler.
* **Isolering:** Ved å kjøre tjenester i Docker-containere uten unødvendige *bind mounts* til sensitive mapper på verten, begrenses konsekvensene (*blast radius*) dersom noe skulle feile eller en modell genererer uønskede kommandoer.

### Nettverk og sikker fjerntilgang

For å kunne bruke plattformen og vekke PC-en utenfra (for eksempel på farten eller via mobilnett), ønsket jeg å unngå klassisk port-forwarding rett mot internett.

* **Tailscale (Mesh VPN):** Begge miljøene bindes sammen med en kryptert WireGuard-basert tunnel via Tailscale.
* **Ingen åpne porter i ruter:** Webgrensesnittet (**Open WebUI**) og administrasjonspaneler er kun tilgjengelig for autoriserte enheter i mitt private Tailnet.
* **Arbeidsflyt på farten:**
  1. Koble til Tailscale på mobil eller laptop.
  2. Trigge **Wake-on-LAN** fra serveren for å starte hoved-PC-en.
  3. Åpne **Open WebUI** og starte dialogen så snart compute-noden og API-et er oppe.

## 6. Læringspunkter og kompetanse

* **Arkitektur og målbar effektivitet:** Erfaring med å skille mellom *frontend/orchestration* (alltid på, lav effekt) og *compute* (on-demand, høy effekt), samt verifisere faktisk strømforbruk med Tapo P115.
* **AI-sikkerhet og risikovurdering:** Praktisk anvendelse av *least privilege*, container-isolering og guardrails fremfor å gi AI ukritisk skrive- og kjøretilgang til systemer.
* **Linux- og containerdrift:** Praktisk oppsett av Ubuntu Server, Docker og Portainer med fokus på stabilitet og enkel vedlikeholdbarhet.
* **Nettverk og sikkerhet:** Implementering av Zero Trust / Mesh VPN (Tailscale), API-kommunikasjon mellom noder over lokalnett og konfigurasjon av Wake-on-LAN på tvers av OS og BIOS/UEFI.