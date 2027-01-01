# Count change log — events.csv

**Status:** Append-only audit trail. Every change to the canonical event count is logged here with the specific events that drove the delta. The dashboard total at any moment equals the row count of `events.csv`; this file explains how that number got there.

Schema per entry:
- Run timestamp (UTC)
- Day N
- Prior count → new count (delta)
- Events added this run (one bullet each, with source)
- Events rejected this run (with validation reason)

For the full forensic explanation of why this ledger exists (and why the dashboard total moved from 160 to 124 on Day 81), see [`count-audit.md`](count-audit.md).

---

## 2026-05-19 · Day 81 · Architectural transition

**Count:** legacy 160 (model-asserted, unverifiable) → 114 (Day-55 dataset seed) → 124 (with 10 backfilled post-Day-55 events).

**Reason for transition.** The legacy `WAVE_DATA` total was the model's running estimate of cumulative events, with a monotonic-merge guard that prevented decreases but did not validate against an event-level ledger. There was no row-by-row audit trail. Inflation drift could not be detected.

Today the architecture flipped: `events.csv` is the canonical ledger. The dashboard total is computed as `row_count(events.csv)`. The model can no longer write counts directly — it proposes new events via the `NEW_EVENTS` block, the script validates each row (required fields: entity, chain, date, wave 1–3, fm_type 1–6, source attribution), dedupes by hash of `operator|chain|date`, and appends only validated rows. Every count change is logged here.

**Events seeded into events.csv on Day 81:**
- 114 rows from `Felsberger_FM_dataset_Day55.csv` (Marco's hand-curated Day-1 to Day-55 dataset).
- 10 post-Day-55 events the bot had been tracking in `RECENT_EVENTS_DATA` but which never appeared in the count:
  - Day 58 (25 Apr) · Saudi Aramco · Crude oil · W1T5 · +$19.50/bbl May Arab Light premium (sovereign signal) · Bloomberg; Daily News Egypt
  - Day 64 (2 May) · KAFCO · Urea/fertilizer · W1T5 · First Hard restart, 1800 t/day ammonia + urea · Operator statement; Reuters
  - Day 65 (3 May) · Lotte Chemical · Naphtha/petchem · W3T5 · Yeosu restart delayed 18 May → 29 May · Seoul Economic Daily; Maybank IB
  - Day 66 (4 May) · US Project Freedom · Crude oil · W1T6 · US Navy escorting merchants through Strait · NPR; AP
  - Day 68 (6 May) · US Navy · Crude oil · W1T6 · Project Freedom paused for nuclear talks · NPR; AP
  - Day 69 (7 May) · EGA · Aluminium · W1T5 · Rehabilitation start confirmed end-May; 12-month recovery · EGA CEO; Al Bayan
  - Day 73 (11 May) · Trump administration · Industrial/other · W1T6 · Ceasefire "on massive life support" · CNN; Reuters
  - Day 74 (12 May) · QatarEnergy · LNG/gas · W1T5 · FM extended through early July; +12 cargoes cancelled · AGBI; CNBC
  - Day 74 (12 May) · Maritime industry · Maritime/port · W3T4 · First explicit Type 4 Distribution signal; Singapore bunker $800/t · WFSB; WaPo; Euronews
  - Day 75 (13 May) · Saudi Aramco · Crude oil · W1T5 · +$15.50/bbl June Arab Light premium · Reuters

**The unaccounted-for 36 events (160 − 124).** No row-level record. These were the model's running estimate accumulating across runs without provenance. The legacy number is retired. Going forward, every count change appears below this entry with the events that drove it.

---

## 19 May · 08:37 UTC · Day 81

**Count:** 124 → 128 (+4)


**Events added (with provenance):**
- `2026-05-15` · Iran IRGC · Strait of Hormuz / Operational · W1T6 · source: IRGC statement
- `2026-05-12` · EIA · Strait of Hormuz / Policy · W1T6 · source: EIA STEO May 2026
- `2026-05-11` · Lotte Chemical · Naphtha / petchem · W1T5 · source: Seoul Economic Daily KOSPI filing
- `2026-05-06` · Maritime industry · Bunker fuel / Type 4 Distribution · W3T4 · source: S&P Global Platts



## 19 May 2026 · Day 81 · Day-81 research batch

**Count:** 124 -> 158 (+34 indicators added via Day-81 research pass; schema also extended with `indicator_class` and `tier` columns)

**Schema change.** Two new columns added to `events.csv`:
- `indicator_class` — FM | Restart | NOTAM | NAVTEX | Sanction | Reserve | Regulatory | Insurance | Industry | Geopolitical | Carrier-advisory | Analyst
- `tier` — `1` (strong signal · admissibility test T1-T4) or `2` (confirmatory · S1-S3). See methodology.md §5b.

All 128 prior rows backfilled with `indicator_class=FM` and `tier=1` (they all passed the original force-majeure admissibility test under the legacy framework).

**Events added (Tier 1 strong signals · 19):**
- `2026-02-06` · OFAC US Treasury · Sanction — initial Iran shadow-fleet designations (pre-crisis)
- `2026-02-27` · OFAC US Treasury · Sanction — Federal Register 2026-03988 incl. LUMA, NIBA tankers
- `2026-02-28` · Iran Civil Aviation Organization · NOTAM — Tehran FIR closure to commercial aviation
- `2026-02-28` · EASA · NOTAM — CZIB 2026-03 initial issue, Middle East / Persian Gulf
- `2026-02-28` · MARAD · NAVTEX — MSCI 2026-001A, Strait of Hormuz / Persian Gulf
- `2026-03-03` · Lloyd's Joint War Committee · Insurance — Listed Areas expanded; entire Arabian Gulf designated conflict zone
- `2026-03-06` · GAIL India · FM — RLNG allocation restriction; impacts Neem Urea
- `2026-03-11` · IEA · Reserve — largest-ever 400 Mbbl coordinated emergency oil stock release
- `2026-03-11` · US DOE · Reserve — 172 Mbbl SPR release announced
- `2026-03-15` · MARAD · NAVTEX — MSCI 2026-001B revision (date approx)
- `2026-04-15` · MARAD · NAVTEX — MSCI 2026-004 Iranian attacks on commercial vessels (date approx)
- `2026-04-22` · Iran CAO · NOTAM — domestic flights resumed; international suspended
- `2026-04-24` · OFAC · Sanction — 19 entities + 19 vessels EO 13902; targets Hengli Petrochemical Dalian
- `2026-04-24` · OFAC · Sanction — General License V issued (30-day Hengli wind-down)
- `2026-04-27` · EU Commission · Regulatory — REACH 2.0 cancelled citing energy-crisis impact
- `2026-04-30` · EASA · NOTAM — CZIB 2026-03-R8 extension to 5 May
- `2026-05-02` · UAE GCAA + GCC CAAs · NOTAM — air traffic operations resumption
- `2026-05-03` · UKMTO · NAVTEX — Advisory 040, bulk carrier attacked 11nm W of Sirik
- `2026-05-05` · UKMTO · NAVTEX — Advisory 041, US Navy in Hormuz repels threats
- `2026-05-08` · IEA · Reserve — ~164 Mbbl deployed (drawdown update)
- `2026-05-12` · EASA · NOTAM — CZIB 2026-03-R10 extension to 27 May
- `2026-05-14` · UKMTO · NAVTEX — vessel boarded 38nm NE of Fujairah; taken toward Iran

**Events added (Tier 2 confirmatory · 11):**
- `2026-03-02` · Lloyd's market · Insurance — AWRP surged 5x to 1-5% hull value
- `2026-03-19` · Lloyd's CEO · Insurance — public statement on cover availability
- `2026-03-25` · Morgan Stanley · Industry — 1.4% global PE / 1.0% global PP under FM
- `2026-04-23` · Cefic · Industry — EU chemical industry approaching point of no return
- `2026-04-23` · IEA chief Birol · Geopolitical — biggest energy security threat in history
- `2026-05-12` · Lufthansa Group · Industry — route suspensions extended (TLV / DXB / multi-Gulf)
- `2026-05-12` · KLM · Industry — RUH / DMM / DXB suspended to 28 June
- `2026-05-12` · Qatar Airways · Industry — Iran flight suspensions to 30 June

**Approximate-date events (3).** MSCI 2026-001B and 2026-004 issued in March and April respectively, exact dates not retrievable due to MARAD page 403; placeholder dates 2026-03-15 and 2026-04-15 noted in source field. Lloyd's AWRP surge dated 2026-03-02 (within 48h of 28 Feb airstrikes per Lloyd's List).

**Reason for batch.** User request: "research if you find any other events in the media or press statements... add NOTAMs as a category and other similar robust statements and indicators." 30 candidates identified via 7 WebSearch queries; 28 admitted after duplicate check; methodology.md §5b two-tier framework added to govern future additions.

## 19 May · 09:29 UTC · Day 81

**Count:** 158 → 161 (+3)


**Events added (with provenance):**
- `2026-05-22` · Iran PGSA · Strait of Hormuz / Governance · WT · source: Lloyd's List Intelligence
- `2026-05-22` · Maritime industry · Bunker fuel / shipping · WT · source: Associated Press
- `2026-05-22` · EGA Al Taweelah · Aluminium · W1T1 · source: AGBI / EnterpriseAM


**Events rejected (validation failed):**
- 2026-05-22 · Lotte Chemical · Naphtha / petchem — REJECTED: FM-class row needs wave 1/2/3; got ''


## 19 May · 09:40 UTC · Day 81

**Count:** 158 → 160 (+2)


**Events added (with provenance):**
- `2026-05-11` · Singapore bunker market · Bunker fuel / maritime · WT · source: VLSFO price $846/mt; B30-VLSFO $1
- `2026-05-12` · QatarEnergy · LNG / gas · W1T5 · source: Tadawul filing


**Events rejected (validation failed):**
- 2026-05-18 · Persian Gulf Strait Authority · Shipping / Hormuz — REJECTED: invalid indicator_class: '1' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])
- 2026-05-16 · Iran Parliament · Shipping / Hormuz — REJECTED: invalid indicator_class: '2' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])
- 2026-05-11 · Lotte Chemical · Naphtha / petchem — REJECTED: invalid indicator_class: '2' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 19 May · 09:54 UTC · Day 81

**Count:** 160 → 163 (+3)


**Events added (with provenance):**
- `2026-05-18` · Iran (PGSA) · Maritime / Strait toll · WT · source: PGSA official launch / Windward
- `2026-05-18` · India-flagged vessel cluster · Maritime / safe passage · WT · source: Windward maritime AI
- `2026-05-15` · Iran IRGC · Strait / operational control · WT · source: Windward SAR imagery


## 19 May · 10:18 UTC · Day 81

**Count:** 164 → 166 (+2)


**Events added (with provenance):**
- `2026-05-18` · Iran PGSA · Maritime / Strait · WT · source: Windward / Lloyd's List
- `2026-05-05` · Saudi Aramco · Crude oil · WT · source: Reuters / Discovery Alert


## 22 May · 00:14 UTC · Day 84

**Count:** 166 → 168 (+2)


**Events added (with provenance):**
- `2026-05-22` · Iran PGSA · Maritime/Strait toll regime · W1T6 · source: Windward 19 May
- `2026-05-20` · Strait of Hormuz · Maritime/shipping · W1T2 · source: straits.live 20 May


**Events rejected (validation failed):**
- 2026-05-18 · Iran PGSA official · Maritime/Strait regulatory — REJECTED: invalid indicator_class: 'Signal' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 23 May · 08:22 UTC · Day 85

**Count:** 175 → 180 (+5)


**Events added (with provenance):**
- `2026-05-20` · Windward AIS Tracking · Hormuz Strait / VLCC transit · WT · source: Windward Maritime AI
- `2026-05-18` · Iran PGSA · Hormuz Strait / transit toll · WT · source: PGSA X account / Iran state media
- `2026-05-22` · Oil Markets · Crude oil / pricing · WT · source: Trading Economics
- `2026-05-20` · Iran-Oman · Hormuz Strait / permanent toll framework · WT · source: Trading Economics citing diplomatic reports
- `2026-05-12` · EIA STEO · Middle East crude production · WT · source: EIA Short-Term Energy Outlook (12 May release)


## 1 Jun · 05:12 UTC · Day 94

**Count:** 180 → 183 (+3)


**Events added (with provenance):**
- `2026-06-01` · Iran PGSA · Strait of Hormuz / Maritime toll · W1T6 · source: Windward (blog 27 May)
- `2026-06-01` · US Treasury · Iran policy / Hormuz toll prevention · WT · source: CNN (28 May)
- `2026-06-01` · Trump Administration · Iran ceasefire memo / nuclear talks · WT · source: Axios (28 May)


**Events rejected (validation failed):**
- 2026-06-01 · QatarEnergy · LNG / Gas — REJECTED: FM-class row needs wave 1/2/3; got ''


## 7 Jun · 04:53 UTC · Day 100

**Count:** 183 → 183 (+0)


**Events added:** none


**Events rejected (validation failed):**
- 2026-06-03 · Formosa Petrochemical · Olefins / naphtha — REJECTED: FM-class row needs wave 1/2/3; got ''


## 10 Jun · 00:22 UTC · Day 103

**Count:** 183 → 184 (+1)


**Events added (with provenance):**
- `2026-06-03` · Formosa Petrochemical · Naphtha / petchem · W3T4 · source: ICIS 3 June direct customer communication


**Events rejected (validation failed):**
- 2026-06-03 · KPC (managing director) · Crude oil / refining — REJECTED: invalid indicator_class: 'Signal' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 16 Jun · 05:28 UTC · Day 109

**Count:** 184 → 188 (+4)


**Events added (with provenance):**
- `2026-06-16` · PGSA Status · Strait of Hormuz / Maritime toll · WT · source: PGSA official statement (1 Jun) + Mondaq (26 May)
- `2026-06-16` · Hormuz Transit Volume · Strait of Hormuz · WT · source: IMF PortWatch (7 Jun) + Straits.live (15 Jun)
- `2026-06-16` · War-Risk Insurance · Maritime / Tanker · WT · source: Straits.live (15 Jun)
- `2026-06-16` · Bunker Fuel East of Suez · Bunker / Distribution · WT · source: Manifold Times / Inchcape (9 Jun)


## 19 Jun · 05:20 UTC · Day 112

**Count:** 188 → 192 (+4)


**Events added (with provenance):**
- `2026-06-18` · Trump-Pezeshkian MOU · Strait of Hormuz / Maritime · WT · source: Reuters / White House
- `2026-06-18` · JMIC Threat Downgrade · Hormuz Strait / Maritime · WT · source: JMIC statement
- `2026-06-18` · Saudi VLCC Transits · Crude oil / Hormuz · WT · source: House of Saud analysis, 17-18 Jun
- `2026-06-19` · PGSA Exemption Asymmetry · Strait of Hormuz / Toll regime · WT · source: Windward / House of Saud, 17-19 Jun


**Events rejected (validation failed):**
- 2026-06-18 · QatarEnergy LNG Ramp Announcement · LNG / gas — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-06-19 · KPC Force Majeure Lift · Crude oil — REJECTED: FM-class row needs wave 1/2/3; got ''


## 25 Jun · 20:20 UTC · Day 118

**Count:** 192 → 194 (+2)


**Events added (with provenance):**
- `2026-06-19` · Lloyd's Market Consortium · Maritime insurance · WT · source: Lloyd's press release 19 Jun 2026
- `2026-06-22` · Indonesia LPG duty exemption · Naphtha / petchem feedstock · WT · source: ICIS / Ministry of Economic Affairs 22 Jun


**Events rejected (validation failed):**
- 2026-06-22 · Iran PGSA · Strait of Hormuz / Maritime — REJECTED: invalid indicator_class: 'Signal' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])
- 2026-06-22 · Kharg Island crude · Crude oil — REJECTED: invalid indicator_class: 'Signal' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])
- 2026-06-24 · EGA Al Taweelah Recycling · Aluminium (circular feedstock) — REJECTED: FM-class row needs wave 1/2/3; got ''


## 28 Jun · 04:46 UTC · Day 121

**Count:** 194 → 194 (+0)


**Events added:** none


**Events rejected (validation failed):**
- 2026-06-22 · Barzan Plant Second Explosion · LNG / helium / urea co-located — REJECTED: invalid indicator_class: 'Kinetic' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])
- 2026-06-25 · Cargo Vessel Projectile Strike ·  — REJECTED: missing chain
- 2026-06-26 · Strait of Hormuz Post-Strike Status Disputed ·  — REJECTED: missing chain


## 1 Jul · 00:18 UTC · Day 124

**Count:** 194 → 197 (+3)


**Events added (with provenance):**
- `2026-06-28` · Windward AIS · Strait of Hormuz / Maritime transits · WT · source: Windward Maritime Intelligence
- `2026-06-28` · First VLCC Return · Crude oil / Hormuz · WT · source: Windward Maritime Intelligence
- `2026-06-25` · Cargo Vessel Strike · Maritime / Hormuz incident · WT · source: gCaptain / MARAD MSCI


## 4 Jul · 03:57 UTC · Day 127

**Count:** 197 → 200 (+3)


**Events added (with provenance):**
- `2026-07-01` · Windward AIS tracking · Strait of Hormuz / Maritime transits · WT · source: Windward Intelligence · 1 Jul 2026
- `2026-06-25` · Ever Lovely · Maritime / Hormuz incident · WT · source: UKMTO / PGSA.IO / gCaptain · 25 Jun 2026
- `2026-06-22` · Barzan plant · Natural gas / domestic supply · WT · source: QatarEnergy statement · 22–24 Jun 2026


## 7 Jul · 04:13 UTC · Day 130

**Count:** 200 → 202 (+2)


**Events added (with provenance):**
- `2026-07-04` · IRGC · Strait of Hormuz / Maritime · WT · source: Windward Intelligence
- `2026-07-06` · Iran · Crude oil export · WT · source: EO satellite imagery


**Events rejected (validation failed):**
- 2026-07-03 · QatarEnergy · LNG / gas — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-07-05 · Windward Intelligence · Maritime transits — REJECTED: invalid indicator_class: '16 outbound); southern corridor preferred; 5 inbound dark' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 10 Jul · 04:09 UTC · Day 133

**Count:** 202 → 208 (+6)


**Events added (with provenance):**
- `2026-07-07` · AL REKAYYAT · LNG / Hormuz shipping · W2T2 · source: Windward MIOC
- `2026-07-07` · WEDYAN · Crude oil / Hormuz shipping · W2T2 · source: UKMTO + Reuters
- `2026-07-08` · US CENTCOM strike · Iran military / Hormuz anti-shipping · WT · source: CENTCOM statement
- `2026-07-09` · IRGC counterstrike · Jordan/US military bases · WT · source: IRGC statement + RFE/RL
- `2026-07-09` · QatarEnergy CEO halt · LNG production / Ras Laffan · W1T5 · source: Bloomberg
- `2026-07-02` · Saudi Aramco / SABIC project cancellation · Petrochemical capex · WT · source: AKM.RU + Saudi Aramco statement


## 13 Jul · 00:07 UTC · Day 136

**Count:** 208 → 210 (+2)


**Events added (with provenance):**
- `2026-07-12` · Cyprus-flagged container ship · Container shipping · WT · source: CENTCOM press release (12 July)
- `2026-07-09` · QatarEnergy CEO · LNG production / Ras Laffan ramp-up · WT · source: Bloomberg / CEO statement (9 July)


**Events rejected (validation failed):**
- 2026-07-12 · IRGC Navy · Strait of Hormuz / governance — REJECTED: invalid indicator_class: '1' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])
- 2026-07-11 · US CENTCOM · Strait of Hormuz / Iranian military strikes — REJECTED: invalid indicator_class: '1' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 16 Jul · 00:07 UTC · Day 139

**Count:** 210 → 213 (+3)


**Events added (with provenance):**
- `2026-07-14` · Stolt Line (Stolt Magnesium) · Chemical tanker · W2T2 · source: UKMTO / Reuters
- `2026-07-11` · LNG carriers (collective) · LNG shipping · W2T2 · source: Kpler / LNG Prime
- `2026-07-14` · Kpler maritime tracking · Maritime incidents · WT · source: Kpler


**Events rejected (validation failed):**
- 2026-07-12 · Qatar Transport Ministry · Maritime / Distribution — REJECTED: FM-class row needs wave 1/2/3; got '—'


## 19 Jul · 00:05 UTC · Day 142

**Count:** 213 → 220 (+7)


**Events added (with provenance):**
- `2026-07-16` · US Navy / CENTCOM · Persian Gulf blockade enforcement · W2T2 · source: CENTCOM press release 16 July
- `2026-07-12` · IRGC Navy · Strait of Hormuz closure · W2T2 · source: IRGC statement 12 July
- `2026-07-12` · Qatar Ministry of Transport · Maritime distribution · W2T4 · source: Qatar MOT official statement 12 July
- `2026-07-18` · IRGC Navy · Strait of Hormuz blockade · W2T2 · source: IRNA statement 18 July
- `2026-07-18` · IRGC Navy · Anti-shipping air defense · WT · source: IRNA / Kpler 18 July
- `2026-07-14` · Stolt Line (Stolt Magnesium) · Chemical tanker / Persian Gulf · W2T2 · source: Kpler / Windward tracking 14 July
- `2026-07-09` · QatarEnergy · LNG production ramp · W1T5 · source: Bloomberg interviews 9 July


## 22 Jul · 00:02 UTC · Day 145

**Count:** 220 → 222 (+2)


**Events added (with provenance):**
- `2026-07-22` · IRGC Navy · Strait of Hormuz blockade · WT · source: IRGC statement + UK Defence Ministry
- `2026-07-22` · Lloyd's List · LNG cargo transits · WT · source: Lloyd's List + Windward Intelligence


**Events rejected (validation failed):**
- 2026-07-22 · QatarEnergy · LNG production output — REJECTED: FM-class row needs wave 1/2/3; got ''


## 25 Jul · 00:13 UTC · Day 148

**Count:** 222 → 225 (+3)


**Events added (with provenance):**
- `2026-07-21` · IRGC Navy · Strait of Hormuz blockade · WT · source: Windward Intelligence
- `2026-07-22` · Strait of Hormuz routing · Container shipping + LNG · WT · source: Windward Intelligence
- `2026-07-18` · S&P Global Energy · LNG / gas · WT · source: S&P Global Energy


## 31 Jul · 00:13 UTC · Day 154

**Count:** 225 → 226 (+1)


**Events added (with provenance):**
- `2026-07-28` · QatarEnergy · LNG / gas · W1T1 · source: Bloomberg / ChemAnalyst


## 4 Aug · 03:32 UTC · Day 158

**Count:** 226 → 227 (+1)


**Events added (with provenance):**
- `2026-08-04` · IRGC Navy · Strait of Hormuz / Shipping · WT · source: IRGC statement 31 July (reporting 2–4 Aug cycle)


**Events rejected (validation failed):**
- 2026-08-02 · German Federal Waterways Administration · Rhine River / Transport — REJECTED: invalid indicator_class: '1' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 7 Aug · 00:43 UTC · Day 161

**Count:** 227 → 229 (+2)


**Events added (with provenance):**
- `2026-08-04` · Rhine River transport · Inland shipping (chemical/fuel) · WT · source: Bloomberg 4 Aug 2026
- `2026-08-02` · US CENTCOM · Strait of Hormuz blockade enforcement · WT · source: CENTCOM press release 2 Aug


## 10 Aug · 02:29 UTC · Day 164

**Count:** 229 → 233 (+4)


**Events added (with provenance):**
- `2026-08-08` · Iran Foreign Ministry · Strait of Hormuz / Shipping · WT · source: CNN Iran Shipping Update
- `2026-08-05` · Houthi forces · Container / tanker shipping · W2T2 · source: Windward Intelligence
- `2026-08-04` · Rhine River · Inland shipping (chemical/fuel) · WT · source: Bloomberg / Baird Maritime
- `2026-07-27` · Saudi Aramco · Crude oil / refined · W1T1 · source: IIR / Saudi Aramco notice


## 13 Aug · 02:42 UTC · Day 167

**Count:** 233 → 237 (+4)


**Events added (with provenance):**
- `2026-08-13` · Rhine River / inland transport · Inland shipping (chemical/fuel) · WT · source: C&EN / Bloomberg / BAM / BfG
- `2026-08-10` · Saudi Aramco · Crude oil / refining · WT · source: IIR Energy alert / Reuters / Bloomberg
- `2026-08-08` · Iran / Oman · Strait of Hormuz / shipping routes negotiation · WT · source: Iranian FM Araghchi / Oman FM
- `2026-08-05` · Houthis · Red Sea / tanker shipping · WT · source: CBS/AFP / Windward


## 16 Aug · 01:54 UTC · Day 170

**Count:** 237 → 239 (+2)


**Events added (with provenance):**
- `2026-08-08` · Houthi forces · Red Sea / tanker shipping · W2T2 · source: IIR Energy Alert + Reuters
- `2026-08-16` · Rhine River transport · Inland shipping (chemical/fuel) · WT · source: WSV forecasts + Bloomberg + C&EN


**Events rejected (validation failed):**
- 2026-08-02 · QatarEnergy · LNG / gas — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-08-10 · Saudi Aramco · Crude oil / Refining — REJECTED: invalid indicator_class: '000 bpd refinery restart delayed to 30 Aug following Houthi strike 8 Aug. Outage now 34+ days (since 27 Jul). Kinetic escalation; geographic expansion to Red Sea-adjacent refinery zone.' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 19 Aug · 01:50 UTC · Day 173

**Count:** 239 → 242 (+3)


**Events added (with provenance):**
- `2026-08-19` · Houthi Forces · Red Sea / tanker shipping · WT · source: Windward Intelligence (17 Aug) + HSToday (Veridium 8 Aug)
- `2026-08-08` · Saudi Aramco · Crude refining / Jazan · WT · source: IIR Energy (10 Aug) + Saudi Ministry statement (8 Aug)
- `2026-08-05` · Houthi Forces · Bab el-Mandeb / tanker shipping · WT · source: UANI (5 Aug) + JMIC (via UANI)


## 22 Aug · 01:47 UTC · Day 176

**Count:** 242 → 247 (+5)


**Events added (with provenance):**
- `2026-08-22` · Houthis · Red Sea tanker shipping · W2T2 · source: Saba news agency 18 Aug
- `2026-08-22` · IRGC Navy · Strait of Hormuz shipping · WT · source: Lloyd's List 19 Aug
- `2026-08-22` · BfG / WSV · Rhine River inland shipping · WT · source: Freight Perspectives 20 Aug
- `2026-08-22` · Panama Canal Authority · Container/bulk shipping · WT · source: ACP notice 24 July
- `2026-08-22` · Houthis · Bab el-Mandeb tanker shipping · WT · source: UANI report 19 Aug


## 25 Aug · 01:49 UTC · Day 179

**Count:** 247 → 249 (+2)


**Events added (with provenance):**
- `2026-08-25` · Strait of Hormuz / IRGC · Shipping (all) · W2T2 · source: Lloyd's List Intelligence · 19 Aug 2026
- `2026-08-25` · Rhine Federal Institute of Hydrology · Inland shipping / chemical / fuel · WT · source: Kaub gauge at 6 cm (record low since 1880); barge loads 27% normal (400 tonnes vs. 1


**Events rejected (validation failed):**
- 2026-08-25 · Iran Foreign Ministry · Strait of Hormuz / shipping route — REJECTED: invalid indicator_class: '2' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])
- 2026-08-18 · Houthi forces · Saudi Aramco Jazan refinery / crude refining — REJECTED: invalid indicator_class: '2' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])
- 2026-08-25 · Panama Canal Authority · Neopanamax container / dry-bulk shipping — REJECTED: invalid indicator_class: '1' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 28 Aug · 05:20 UTC · Day 182

**Count:** 249 → 252 (+3)


**Events added (with provenance):**
- `2026-08-18` · Houthi Forces · Refined products / Red Sea shipping · W2T1 · source: Houthi Saba News Agency
- `2026-08-24` · Houthi Forces · Crude oil tanker / Red Sea shipping · W2T2 · source: UKMTO / Bahri statement
- `2026-08-24` · Panama Canal Authority · Container and dry-bulk shipping · WT · source: Transit capacity cut: 36→34 vessels/day from 3 Sept


## 31 Aug · 05:25 UTC · Day 185

**Count:** 252 → 256 (+4)


**Events added (with provenance):**
- `2026-08-28` · QatarEnergy · LNG / helium / urea · W1T5 · source: QatarEnergy press release + buyer notifications
- `2026-08-24` · Houthis · Red Sea tanker shipping · W2T2 · source: UKMTO NAVTEX + Houthi military claim
- `2026-08-05` · BfG / Rhine Federal Institute · EU inland shipping / chemical / fuel · WT · source: Bundesanstalt für Gewässerkunde (BfG) official gauge
- `2026-08-08` · Iran Ministry of Foreign Affairs · Strait of Hormuz shipping coordination · WT · source: Foreign Minister Abbas Araghchi press statement (8 Aug)


**Events rejected (validation failed):**
- 2026-08-12 · Covestro · EU chemical / Rhine shipping — REJECTED: FM-class row needs wave 1/2/3; got ''


## 1 Sep · 05:00 UTC · Day 186

**Count:** 256 → 257 (+1)


**Events added (with provenance):**
- `2026-09-01` · QatarEnergy · LNG / Ras Laffan · W1T5 · source: Edison notification via Italy GME 31 Aug 2026


## 4 Sep · 00:01 UTC · Day 189

**Count:** 257 → 260 (+3)


**Events added (with provenance):**
- `2026-09-01` · QatarEnergy · LNG / natural gas · W1T5 · source: Bloomberg · 28 Aug–1 Sept
- `2026-09-04` · BfG · Inland shipping / chemical / fuel · WT · source: BfG forecast · 4 Sept
- `2026-08-24` · Houthis · Red Sea / crude oil tanker · WT · source: Al Jazeera · UKMTO · 24 Aug


**Events rejected (validation failed):**
- 2026-09-02 · US Military · Shipping / Iranian tankers — REJECTED: invalid indicator_class: '2' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 14 Sep · audit · Day 199

**Count:** 260 → 261 (+1) — one-time ledger audit (methodology §5c). Context: API credit balance exhausted on 7 and 10 Sep (both cadence runs failed all hourly attempts; 9-day gap 4→13 Sep); 13 Sep run added 0 events.


**Rows removed (19) — duplicates, status readings, corrupted:**
- `2026-07-14` · Stolt Line (Stolt Magnesium) · Chemical tanker / Persian Gulf · FM/T1 — duplicate (Kpler/Windward) of `2026-07-14 · Stolt Line (Stolt Magnesium) · Chemical tanker` (UKMTO/Reuters)
- `2026-07-09` · QatarEnergy CEO · LNG production / Ras Laffan ramp-up · Industry/T2 — duplicate of `2026-07-09 · QatarEnergy CEO halt · LNG production / Ras Laffan`
- `2026-07-09` · QatarEnergy · LNG production ramp · FM/T2 — duplicate of `2026-07-09 · QatarEnergy CEO halt · LNG production / Ras Laffan`
- `2026-05-18` · Iran (PGSA) · Maritime / Strait toll · Regulatory/T1 — duplicate of `2026-05-18 · Iran PGSA · Hormuz Strait / transit toll` (PGSA first-party)
- `2026-05-18` · Iran PGSA · Maritime / Strait · Geopolitical/T1 — duplicate of `2026-05-18 · Iran PGSA · Hormuz Strait / transit toll`
- `2026-05-15` · Iran IRGC · Strait / operational control · Regulatory/T1 — duplicate (Windward imagery) of `2026-05-15 · Iran IRGC · Strait of Hormuz / Operational` (IRGC statement)
- `2026-05-12` · QatarEnergy (mid-June FM extension) · LNG / gas · FM/T1 — duplicate of `2026-05-12 · QatarEnergy · LNG / gas` (Tadawul filing); the +12 Edison cargoes detail merged into the kept row
- `2026-05-12` · EIA · Strait of Hormuz / Policy · FM/T1 — EIA outlook misclassified as FM; same STEO release as the kept `EIA STEO` row
- `2026-08-04` · Rhine River transport · Inland shipping (chemical/fuel) · Regulatory/T1 — duplicate of `2026-08-04 · Rhine River` (same Kaub 21 cm reading)
- `2026-08-08` · Iran Foreign Ministry · Strait of Hormuz / Shipping · Geopolitical/T2 — duplicate of `2026-08-08 · Iran / Oman · Strait of Hormuz / shipping routes negotiation`
- `2026-08-05` · Houthis · Red Sea / tanker shipping · Carrier-advisory/T2 — duplicate of `2026-08-05 · Houthi forces · Container / tanker shipping` (NCC WAFA strike)
- `2026-08-16` · Rhine River transport · Inland shipping (chemical/fuel) · Regulatory/T1 — status reading (Kaub 14 cm) — §5c.2; the 13 Aug row already carries the trough-phase signal
- `2026-08-22` · Houthis · Red Sea tanker shipping · FM/T1 — cross-date duplicate of `2026-08-18 · Houthi Forces · Refined products / Red Sea shipping` (third Jazan strike, restart to 30 Aug)
- `2026-08-25` · Rhine Federal Institute of Hydrology · Inland shipping / chemical / fuel · Regulatory/T1 — corrupted (unquoted comma split source/notes) AND contradicted by source record: Ports Europe reports Kaub 75 cm on 25 Aug; the ~6 cm minimum was 14 Aug
- `2026-08-24` · Panama Canal Authority · Container and dry-bulk shipping · Regulatory/T1 — corrupted row (advisory text sat in the source column; advisory actually dated 20 Aug) — replaced by the backfilled `2026-08-20 · Panama Canal Authority` row
- `2026-08-24` · Houthis · Red Sea tanker shipping · FM/T1 — duplicate of `2026-08-24 · Houthi Forces · Crude oil tanker / Red Sea shipping` (tanker Amzan)
- `2026-08-05` · BfG / Rhine Federal Institute · EU inland shipping / chemical / fuel · Regulatory/T1 — status reading (Kaub 20 cm) — §5c.2, no threshold crossing beyond the 4 Aug record row
- `2026-08-08` · Iran Ministry of Foreign Affairs · Strait of Hormuz shipping coordination · Geopolitical/T2 — duplicate of `2026-08-08 · Iran / Oman · Strait of Hormuz / shipping routes negotiation`
- `2026-08-24` · Houthis · Red Sea / crude oil tanker · NAVTEX/T1 — duplicate of `2026-08-24 · Houthi Forces · Crude oil tanker / Red Sea shipping` (tanker Amzan)


**Rows corrected (3):**
- `2026-05-15 · Iran IRGC · Strait of Hormuz / Operational` FM/T1 → Geopolitical/T2 (an IRGC statement is a sovereign signal, not an operator FM).
- `2026-05-12 · QatarEnergy · LNG / gas` notes merged with the removed duplicate (+12 Edison cargoes).
- `2026-05-12 · EIA STEO` indicator_class Reserve → Regulatory (agency publication with stable doc ID; not an SPR action). Tier 1 unchanged.


**Events backfilled (20) with provenance (missed or rejected by the cron):**
- `2026-05-08` · PT Freeport Indonesia (Grasberg) · Copper / gold (Grasberg) · Restart/T1 · hormuz_linked=False · source: PTFI statement 8 May 2026 (Reuters via MINING.COM); FCX quarterly filing reiterates end-2027 (Mining Weekly 12 May)
- `2026-07-16` · BASF · Plasticizers (DINP / DPHP) / Ludwigshafen · FM/T1 · hormuz_linked=False · source: Chemical Week 17/24 Aug 2026; chemicalsblog.com
- `2026-08-05` · BASF · Surfactants / European sites · FM/T1 · hormuz_linked=False · source: BASF customer notice (dated 29 Jul per Chemical Week); C&EN Business Watch 5 Aug 2026
- `2026-08-07` · Covestro · Polyether polyols / Dormagen · FM/T1 · hormuz_linked=False · source: Covestro statement 7 Aug 2026 (C&EN; PUdaily; Investing.com)
- `2026-08-14` · CMA CGM · Container shipping / Amazon River (Manaus) · Carrier-advisory/T2 · hormuz_linked=False · source: CMA CGM customer advisory (Gazeta da Amazonia 14 Aug 2026; Container News)
- `2026-08-18` · UKMTO · Shipping (all) · NAVTEX/T1 · hormuz_linked=True · source: UKMTO incident ec569681-62a5-4bed-a639-a939d6363fb9 (Al Jazeera 18 Aug 2026)
- `2026-08-20` · Panama Canal Authority · Container / dry-bulk shipping · Regulatory/T1 · hormuz_linked=False · source: ACP Advisory to Shipping 20 Aug 2026 (DTN 2 Sep; WorldCargo News 7 Sep)
- `2026-08-26` · Ningbo-Zhoushan Port · Container shipping / port operations · Carrier-advisory/T2 · hormuz_linked=False · source: Kuehne+Nagel operational advisory 26-28 Aug 2026
- `2026-08-27` · Port of Shanghai (Yangshan / Waigaoqiao) · Container shipping / port operations · Carrier-advisory/T2 · hormuz_linked=False · source: Kuehne+Nagel operational advisory 27-28 Aug 2026
- `2026-09-01` · Valero Port Arthur refinery · Crude refining (385 kb/d) · Industry/T2 · hormuz_linked=False · source: Hydrocarbon Processing 2 Sep 2026 (people familiar with operations)
- `2026-09-01` · JMIC · Shipping (all) · NAVTEX/T1 · hormuz_linked=True · source: JMIC Advisory Note 1 Sep 2026 (Al Jazeera 3 Sep; JMIC August statistics)
- `2026-09-02` · ver.di (German seaports) · Container shipping / port operations · Industry/T2 · hormuz_linked=False · source: ver.di strike call; Kuehne+Nagel and Bertling client notices 2 Sep 2026
- `2026-09-04` · FNV Havens (Dutch ports) · Container shipping / port operations · Industry/T2 · hormuz_linked=False · source: FNV Havens; Port of Rotterdam Authority via WorldCargo News 4 Sep 2026
- `2026-09-04` · CMA CGM · Container shipping / Amazon River (Manaus) · Carrier-advisory/T2 · hormuz_linked=False · source: CMA CGM customer advisory 4 Sep 2026 (Container News)
- `2026-09-05` · US CENTCOM · Crude oil tankers (Iranian) · Geopolitical/T2 · hormuz_linked=True · source: CENTCOM statement 5 Sep 2026 (CNBC; Washington Post; Al Jazeera)
- `2026-09-07` · Panama Canal Authority · Container / dry-bulk shipping · Regulatory/T1 · hormuz_linked=False · source: ACP announcement 7 Sep 2026 (WorldCargo News)
- `2026-09-09` · US CENTCOM / IRGC · Crude oil tankers (Iranian) + Gulf of Oman shipping · Geopolitical/T2 · hormuz_linked=True · source: CENTCOM and IRGC statements 9 Sep 2026 (Al Jazeera)
- `2026-09-13` · UKMTO · Shipping (all) · NAVTEX/T1 · hormuz_linked=True · source: UKMTO incident report 13 Sep 2026 (CNBC; CNN; Deccan Herald)
- `2026-09-13` · Iranian commercial vessel (Qeshm) · Shipping (all) · Geopolitical/T2 · hormuz_linked=True · source: Iranian state media via CNN / CNBC 13 Sep 2026
- `2026-09-13` · Iran-Gulf states Oman talks · Strait of Hormuz governance · Geopolitical/T2 · hormuz_linked=True · source: CNN / CNBC 13 Sep 2026


**Process changes shipped with this entry:** tail-anchored NEW_EVENTS parser + `events-quarantine.csv` (rejected rows re-presented to the model); §5c near-duplicate guard (logged here from now on); full-ledger dashboard feed (tier tiles previously computed from a 220-row cap: page showed T1=176 vs ledger 215); rotating non-Hormuz search theme with a script-computed quota; workflow catch-up when a cadence day is missed.

## 16 Sep · 00:14 UTC · Day 201

**Count:** 261 → 262 (+1)


**Events added (with provenance):**
- `2026-09-11` · Saudi Aramco · Crude oil export / East-West pipeline · W2T2 · source: Saudi Ministry of Energy (11 Sept)


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-08-28 · QatarEnergy · LNG / natural gas — REJECTED: FM-class row needs wave 1/2/3; got ''


## 22 Sep · 00:02 UTC · Day 207

**Count:** 262 → 265 (+3)


**Events added (with provenance):**
- `2026-09-15` · Panama Canal Authority · Container / dry-bulk shipping · WT · source: Panama Canal Authority
- `2026-09-14` · Houthi Forces · Red Sea / tanker shipping · WT · source: AP News
- `2026-09-16` · Windward Intelligence · Strait of Hormuz shipping · WT · source: Windward (16 Sept)


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-09-16 · Saudi Aramco · Crude oil / East-West pipeline — REJECTED: invalid indicator_class: '9 damaged 11 Sept' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 25 Sep · 01:26 UTC · Day 210

**Count:** 265 → 267 (+2)


**Events added (with provenance):**
- `2026-09-24` · Rhine River / BfG · Inland shipping / chemical / fuel · WT · source: Bloomberg (24 Sep)
- `2026-09-23` · Iran (political statement) · Strait of Hormuz governance · WT · source: CNBC (23 Sep)


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-09-22 · Saudi Aramco · Crude oil export / East-West pipeline — REJECTED: FM-class row needs wave 1/2/3; got ''


## 28 Sep · 00:39 UTC · Day 213

**Count:** 267 → 268 (+1)


**Events added (with provenance):**
- `2026-09-24` · Houthi Forces · Red Sea tanker shipping · WT · source: Windward Intelligence (24 Sept)


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-09-24 · Rhine BfG · Inland shipping / chemical / fuel → duplicates existing `2026-09-24 · Rhine River / BfG · Inland shipping / chemical / fuel`


## 1 Oct · 02:04 UTC · Day 216

**Count:** 268 → 272 (+4)


**Events added (with provenance):**
- `2026-09-30` · Rhine River · Inland shipping / chemical distribution · WT · source: BfG / Bloomberg (30 Sep)
- `2026-09-28` · Panama Canal Authority · Container / LNG / dry-bulk shipping · WT · source: ACP Advisory (28 Sep)
- `2026-09-28` · Antofagasta Minerals (Centinela) · Copper mining · WT · source: Mining.com / Union statement (28 Sep)
- `2026-09-23` · BHP Escondida · Copper mining · WT · source: Reuters / Mining.com (23 Sep)


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-09-29 · QatarEnergy · LNG / natural gas — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-09-22 · Saudi Aramco · Crude oil / East-West pipeline — REJECTED: FM-class row needs wave 1/2/3; got ''


## 4 Oct · 02:32 UTC · Day 219

**Count:** 272 → 273 (+1)


**Events added (with provenance):**
- `2026-10-01` · Trump administration · Crude oil / geopolitical · WT · source: Trump statement 2 Oct


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-10-04 · QatarEnergy · LNG / natural gas — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-10-01 · Kaub gauge recovery · Inland shipping / chemicals — REJECTED: invalid indicator_class: 'forecast to 23 cm by 9 Oct; recovery trajectory below 77 cm threshold active' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 15 Oct · 21:21 UTC · Day 230

**Count:** 273 → 277 (+4)


**Events added (with provenance):**
- `2026-10-11` · Hormuz shipping corridor · Crude shipping · WT · source: Windward / Kpler / Al Jazeera (12 Oct)
- `2026-10-14` · UN FAO Food Security · Fertilizer / global food · WT · source: Al Jazeera (14 Oct)
- `2026-10-15` · Panama Canal Authority · Container shipping · WT · source: ACP notice (28 Sep effective 15 Oct)
- `2026-10-15` · QatarEnergy LNG October forecast · LNG / natural gas · WT · source: Kpler (via Jakarta Post 15 Oct)


## 16 Oct · 00:20 UTC · Day 231

**Count:** 277 → 281 (+4)


**Events added (with provenance):**
- `2026-10-12` · Iran (IRGC) · Strait of Hormuz / crude shipping · WT · source: Al Jazeera · 12 Oct
- `2026-10-11` · Kpler · Hormuz crude transits · WT · source: Kpler intelligence · 15 Oct
- `2026-10-14` · Iran (military expansion) · Strait of Hormuz / military operations · WT · source: Al Jazeera · 14 Oct
- `2026-10-14` · Sigma Lithium · Lithium mining · W1T1 · source: Investing News · 1 Oct


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-10-15 · QatarEnergy LNG · LNG / natural gas — REJECTED: FM-class row needs wave 1/2/3; got ''


## 19 Oct · 01:09 UTC · Day 234

**Count:** 281 → 284 (+3)


**Events added (with provenance):**
- `2026-10-17` · Iran (IRGC + Foreign Ministry) · Strait of Hormuz / Crude & LNG shipping · WT · source: IRNA / Capital News Point (17 Oct)
- `2026-10-13` · GFS Pride · Container shipping · WT · source: CNN video verification (13 Oct)
- `2026-10-06` · Everstream Analytics · Container shipping / Yanbu port · WT · source: Everstream Port Congestion Report (14 Oct sourcing 6 Oct alert)


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-10-08 · Saudi Aramco · Crude oil / East-West pipeline — REJECTED: invalid indicator_class: 'Signal' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-10-12 · Iran (IRGC Navy) · Strait of Hormuz / crude-oil shuttle → duplicates existing `2026-10-12 · Iran (IRGC) · Strait of Hormuz / crude shipping`


## 25 Oct · 01:04 UTC · Day 240

**Count:** 284 → 287 (+3)


**Events added (with provenance):**
- `2026-10-22` · Saudi Aramco · Crude oil / corporate headquarters · WT · source: Aramco press / RFE/RL
- `2026-10-23` · IRGC · Strait of Hormuz / crude and tanker shipping · WT · source: IRGC statement / Al Jazeera
- `2026-10-25` · Aramco CEO · Crude oil / East-West pipeline expansion · WT · source: Aramco CEO press (Al Arabiya 23 Oct)


## 28 Oct · 05:30 UTC · Day 243

**Count:** 287 → 293 (+6)


**Events added (with provenance):**
- `2026-10-27` · Saudi Aramco · Crude oil / East-West pipeline + Yanbu export · WT · source: Bloomberg · 27 Oct
- `2026-10-16` · INEOS Oxide · Ethylene oxide / Texas Bayport site · W1T1 · source: Polymerupdate · 16 Oct
- `2026-10-09` · Iran (IRGC) · Strait of Hormuz enforcement + Gulf of Oman · WT · source: Euronews · 9 Oct
- `2026-10-23` · UKMTO · Tanker shipping / Strait of Hormuz + Gulf of Oman · WT · source: UKMTO maritime alert · 23 Oct
- `2026-10-27` · Iran (state media unverified) · Crude oil tanker / mine strike (claim) · WT · source: WANA News Agency / 7 outlets · 27 Oct
- `2026-10-26` · SABIC · Petrochemical startups / Gulf region · WT · source: Discovery Alert / 26 Oct


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-10-28 · QatarEnergy · LNG / natural gas — REJECTED: FM-class row needs wave 1/2/3; got ''


## 31 Oct · 00:42 UTC · Day 246

**Count:** 293 → 299 (+6)


**Events added (with provenance):**
- `2026-10-27` · QatarEnergy · LNG / natural gas · W3T5 · source: QatarEnergy press + Edison regulatory filing · 27 Oct
- `2026-10-29` · QatarEnergy · LNG / natural gas · WT · source: QatarEnergy + Woodside press release · 29 Oct
- `2026-10-28` · Petronet LNG · LNG regasification / feedstock / propane · W3T3 · source: energynews.pro · 28 Oct
- `2026-10-30` · IRGC Navy · Strait of Hormuz / tanker shipping · WT · source: UKMTO / IRGC claim / CENTCOM denial · 30 Oct
- `2026-10-30` · Houthi Forces · Saudi Arabia / crude oil / refining · WT · source: Reuters + AP · 29–30 Oct
- `2026-10-26` · IRGC + Iran Foreign Ministry · Strait of Hormuz / shipping · WT · source: IRGC statement via House of Saud + straits.live · 26 Oct


## 1 Nov · 02:08 UTC · Day 247

**Count:** 299 → 305 (+6)


**Events added (with provenance):**
- `2026-11-01` · QatarEnergy · LNG / natural gas · W3T5 · source: Edison SpA / Petrobangla statement · 28 Oct
- `2026-11-01` · Petrobangla · LNG / natural gas · W3T5 · source: Petrobangla chairman statement · Reuters 1 Nov
- `2026-11-01` · Pakistan SSGC · LNG / natural gas · WT · source: Pakistan Today · 1 Nov
- `2026-11-01` · IRGC Navy · Strait of Hormuz / tanker shipping · WT · source: UKMTO incident advisory · 1 Nov · Iran claim contested by CENTCOM
- `2026-11-01` · Saudi Aramco · East-West Pipeline / crude oil · WT · source: Saudi Aramco statement · Oilprice 4 Nov
- `2026-11-01` · Panama Canal Authority · Container shipping / dry-bulk / LNG · WT · source: ACP draft advisory · 28 Oct


## 4 Nov · 02:15 UTC · Day 250

**Count:** 305 → 311 (+6)


**Events added (with provenance):**
- `2026-10-29` · Formosa Petrochemical · Ethylene / Polyethylene · W3T3 · source: Plastics Today · 2 Nov
- `2026-11-01` · Egypt (State Gas Authority) · Fertilizer / Natural Gas · WT · source: Egyptian Exchange / Zawia3 · 3 Nov
- `2026-11-01` · Pakistan (Government) · Fertilizer / Urea · WT · source: Pakistan Tribune / Government statement · 1 Nov
- `2026-11-01` · Selat Storm (Seabulk Intl) · Offshore tug / Strait of Hormuz · WT · source: UKMTO / Vanguard Tech · 2 Nov
- `2026-11-02` · Tanker (Arabian Gulf) · Crude oil / Tanker shipping · WT · source: UKMTO / JMIC · 2 Nov
- `2026-11-04` · Tanker (off Oman) · Crude oil / Tanker shipping · WT · source: UKMTO / JMIC / Eurasia Review · 4 Nov


## 7 Nov · 00:04 UTC · Day 253

**Count:** 311 → 314 (+3)


**Events added (with provenance):**
- `2026-11-06` · Tanker (unnamed Greek-operated) · Tanker shipping · WT · source: UKMTO/Riviera
- `2026-11-05` · JMIC Update 111 · Hormuz threat assessment · WT · source: US Navy/UKMTO
- `2026-11-03` · Saudi Aramco · Crude oil / East-West pipeline expansion · WT · source: Aramco Q3 earnings call


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-11-01 · Egypt State Gas Authority · Fertilizer / Natural gas → duplicates existing `2026-11-01 · Egypt (State Gas Authority) · Fertilizer / Natural Gas`


## 10 Nov · 02:01 UTC · Day 256

**Count:** 314 → 317 (+3)


**Events added (with provenance):**
- `2026-11-08` · JMIC Advisory Update 112 · Strait of Hormuz / Maritime attacks · WT · source: JMIC Advisory Update 112 (8 Nov)
- `2026-11-09` · ILWU Local 26 Labor Agreement · Container shipping / Port of Los Angeles-Long Beach · WT · source: PMA statement (9 Nov)
- `2026-11-06` · QatarEnergy · LNG / United States procurement · WT · source: EnergyNews.pro (6 Nov)


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-11-08 · Navig8 Messi (Seabulk International) · Crude oil tanker / Strait of Hormuz attack — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-11-05 · Greek-operated tanker (unnamed) · Tanker shipping / Arabian Gulf attack — REJECTED: FM-class row needs wave 1/2/3; got ''


## 13 Nov · 06:32 UTC · Day 259

**Count:** 317 → 321 (+4)


**Events added (with provenance):**
- `2026-11-11` · Orlen · LNG / long-term contract termination · W3T6 · source: Orlen regulatory filing (11 Nov)
- `2026-11-12` · JMIC / UKMTO · Strait of Hormuz / maritime attacks · WT · source: JMIC Advisory Update 112 (12 Nov)
- `2026-11-11` · NCC Fajr · Tanker / Strait of Hormuz attack · WT · source: UKMTO warning reclassified 12 Nov
- `2026-11-10` · Tanker (unnamed · VLCC Fujairah Energy variant) · Arabian Gulf / tanker attack with casualties · WT · source: UKMTO Warning 203-26 (issued 12 Nov · time-late report)


## 16 Nov · 01:57 UTC · Day 262

**Count:** 321 → 322 (+1)


**Events added (with provenance):**
- `2026-11-14` · IRGC Navy · Strait of Hormuz / tanker mine strike claims · WT · source: IRNA / IRGC claims · 13–14 Nov


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-11-11 · Orlen · LNG / QatarEnergy long-term contract — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-11-09 · Saudi Aramco · East-West Pipeline / Madinah strike — REJECTED: invalid indicator_class: '1' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


## 19 Nov · 03:18 UTC · Day 265

**Count:** 322 → 328 (+6)


**Events added (with provenance):**
- `2026-11-17` · Navig8 Messi · Tanker / crude oil / Strait of Hormuz attack · WT · source: UKMTO Warning / Vanguard Maritime / ADNOC press release (17 Nov)
- `2026-11-16` · Tara Gas · LPG carrier / Strait of Hormuz attack · WT · source: UKMTO Warning 196-26 (16 Nov) / Seatrade Maritime
- `2026-11-18` · ILWU Local 26 · LA-Long Beach container port / labor strike · WT · source: Pacific Maritime Association statement (18 Nov) / multiple shipping outlets
- `2026-11-10` · INEOS Cologne · Petrochemical / Rhine barge logistics · WT · source: Rigzone / Bloomberg (5 Nov reported; Nov 10 date of output acknowledgment)
- `2026-11-10` · WSV Germany / Rhine Kaub · River barge transport / Europe logistics · WT · source: WSV waterways authority official gauge (10 Nov) / River Cruise Advisor / Swiss Info
- `2026-11-02` · Panama Canal Authority · Container / LNG shipping · WT · source: Panama Canal Authority advisory (3 Nov) / Supply Chain Brain / Splash247


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-11-14 · IRGC Navy · Strait of Hormuz / tanker mine claims → duplicates existing `2026-11-14 · IRGC Navy · Strait of Hormuz / tanker mine strike claims`


## 22 Nov · 03:03 UTC · Day 268

**Count:** 328 → 331 (+3)


**Events added (with provenance):**
- `2026-11-21` · Tanker (unnamed UKMTO 216-26) · Strait of Hormuz attack · WT · source: UKMTO Warning 216-26 (21 Nov)
- `2026-11-21` · Iran Navy (mine-strike claim) · Strait of Hormuz naval mine strike · WT · source: Iranian state media (IRGC Navy statement 21 Nov)
- `2026-11-21` · ILWU Local 26 / PMA · Port of LA-Long Beach container labor · WT · source: PMA press release 21 Nov


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-11-20 · Tanker (unnamed UKMTO 215-26) · Strait of Hormuz attack → duplicates existing `2026-11-21 · Tanker (unnamed UKMTO 216-26) · Strait of Hormuz attack`


## 25 Nov · 00:35 UTC · Day 271

**Count:** 331 → 331 (+0)


**Events added:** none


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-11-23 · Southern Natural Gas · Natural gas pipeline — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-11-22 · QatarEnergy · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-11-21 · ILWU Local 26 · Container shipping / LA-Long Beach → duplicates existing `2026-11-21 · ILWU Local 26 / PMA · Port of LA-Long Beach container labor`


## 28 Nov · 07:38 UTC · Day 274

**Count:** 331 → 335 (+4)


**Events added (with provenance):**
- `2026-11-27` · QatarEnergy · LNG · W3T5 · source: National News
- `2026-11-26` · Kun Peng (Hong Kong tanker) · Crude oil tanker / Strait of Hormuz · WT · source: UKMTO Warning 219-26
- `2026-11-23` · DRC (ARECOMS regulator) · Cobalt / global export · WT · source: Bloomberg/Shanghai Metals
- `2026-11-22` · Southern Natural Gas · Natural gas pipeline · W1T1 · source: ChemAnalyst


## 1 Dec · 06:44 UTC · Day 277

**Count:** 335 → 337 (+2)


**Events added (with provenance):**
- `2026-12-01` · UKMTO · Strait of Hormuz attack · WT · source: UKMTO Warning 220-26 (24 Nov)
- `2026-11-30` · DRC (ARECOMS) · Cobalt export · WT · source: ARECOMS Notice 2026/004 (30 Nov)


## 4 Dec · 05:52 UTC · Day 280

**Count:** 337 → 342 (+5)


**Events added (with provenance):**
- `2026-12-02` · MT LEADER · Crude oil / Strait of Hormuz · WT · source: India Ministry of Shipping · 1 Dec
- `2026-12-02` · MT GLASGOW · LNG / Strait of Hormuz shipping · WT · source: India Ministry of Shipping · 2 Dec
- `2026-12-03` · Iran IRGC Navy · Strait of Hormuz / Naval mine strike · WT · source: IRGC statement · 3 Dec
- `2026-12-02` · Panama Canal Authority · Container / LNG shipping · WT · source: ACP Advisory to Shipping · 2 Dec
- `2026-12-02` · German Waterways Authority (WSV) · Rhine barge logistics / low water · WT · source: WSV gauge forecasts via Platts (S&P Global Energy) · 2 Dec


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-11-30 · DRC (ARECOMS) · Cobalt / global export ban → duplicates existing `2026-11-30 · DRC (ARECOMS) · Cobalt export`


## 7 Dec · 02:28 UTC · Day 283

**Count:** 342 → 344 (+2)


**Events added (with provenance):**
- `2026-12-05` · Iran IRGC Navy · Strait of Hormuz shipping / tanker attacks · WT · source: UKMTO Warning 2026-12-05 / Al Jazeera 5 Dec
- `2026-12-06` · Iran Army · Strait of Hormuz shipping / mine-strike claims · WT · source: Iranian state media / Manila Times 7 Dec


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-12-04 · NGPL · Natural gas pipeline — REJECTED: invalid indicator_class: 'Segment 8 Permian Zone) effective 4 Dec through 31 Dec. Combined with ongoing CS 167 FM' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])
- 2026-12-06 · Transnet Port Terminals · Container shipping / 5 terminals — REJECTED: invalid indicator_class: 'Cape Town' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])
- 2026-12-05 · QatarEnergy · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-12-05 · Rhine waterway · River barge logistics — REJECTED: invalid indicator_class: 'bottoming at 50s–60s cm 10–12 Dec before recovery. No operator FM declared; barge carrying-capacity restrictions effective; river cruise lines canceling departures. BASF / Covestro / INEOS Cologne feedstock dependencies on naphtha barge supply.' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-12-02 · Panama Canal Authority · Container / dry-bulk shipping → duplicates existing `2026-12-02 · Panama Canal Authority · Container / LNG shipping`
- 2026-11-30 · DRC cobalt export ban · Cobalt / global commodity export → duplicates existing `2026-11-30 · DRC (ARECOMS) · Cobalt export`


## 10 Dec · 04:03 UTC · Day 286

**Count:** 344 → 348 (+4)


**Events added (with provenance):**
- `2026-12-06` · Transnet Port Terminals · Container shipping / 5 terminals · W2T4 · source: Transnet media release 6 Dec
- `2026-12-09` · El Paso Natural Gas (EPNG) · Natural gas pipeline · W1T1 · source: Enercast FERC filing 8 Dec 23:31 UTC
- `2026-12-08` · Qatari LNG tanker · Shipping / LNG · WT · source: UKMTO / Qatar Foreign Ministry 8–9 Dec
- `2026-12-06` · UKMTO · Shipping / multi-commodity · WT · source: JMIC Advisory Update 120 (6 Dec) + UKMTO advisories 230-26 through 234-26


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-12-08 · QatarEnergy · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-12-02 · Panama Canal Authority · Container / Neopanamax shipping → duplicates existing `2026-12-02 · Panama Canal Authority · Container / LNG shipping`


## 13 Dec · 08:31 UTC · Day 289

**Count:** 348 → 352 (+4)


**Events added (with provenance):**
- `2026-12-13` · Iran IRGC Navy · Strait of Hormuz shipping · WT · source: Mehr News / IRGC statement 13 Dec
- `2026-12-12` · UKMTO · Strait of Hormuz shipping · WT · source: UKMTO Warning 234-26 (12 Dec)
- `2026-12-04` · Panama Canal Authority · Container / dry-bulk shipping · WT · source: ACP Advisory A-44-2026 (4 Dec)
- `2026-12-03` · Foxconn · Electronics / semiconductor assembly · WT · source: PartFinder supply-chain intelligence (3 Dec)


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-12-09 · QatarEnergy · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''


## 16 Dec · 06:30 UTC · Day 292

**Count:** 352 → 356 (+4)


**Events added (with provenance):**
- `2026-12-14` · Petronet LNG · LNG · WT · source: Petronet LNG NSE disclosure 14 Dec 2026
- `2026-12-14` · UKMTO · Shipping · WT · source: UKMTO Warning 241-26 · 14 Dec 00:05 UTC
- `2026-12-14` · Qatari LNG tanker · Shipping · WT · source: Nakilat statement · 14 Dec
- `2026-12-14` · Rhine Waterway · River barge logistics · WT · source: PEGELONLINE gauge & rivercruiseadvisor.com 14 Dec


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-12-14 · QatarEnergy · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''


## 19 Dec · 04:59 UTC · Day 295

**Count:** 356 → 359 (+3)


**Events added (with provenance):**
- `2026-12-17` · DRC (ARECOMS regulator) · Cobalt · WT · source: Bloomberg Cobalt Watch 17 Dec; Shanghai Metals Market 17 Dec; Polis Analysis 17 Dec
- `2026-12-16` · Zimbabwe Presidency · Lithium · WT · source: Shanghai Metals Market 17 Dec; SMM 17 Dec
- `2026-12-16` · UKMTO · Shipping · WT · source: UKMTO Warning 250-26 (16 Dec); ABC News 17 Dec; Gulf News 19 Dec


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-12-14 · QatarEnergy · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-12-08 · Explosives supplier (Turkey) · Industrial — REJECTED: FM-class row needs wave 1/2/3; got ''


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-12-02 · Panama Canal Authority · Shipping → duplicates existing `2026-12-02 · Panama Canal Authority · Container / LNG shipping`


## 22 Dec · 03:52 UTC · Day 298

**Count:** 359 → 367 (+8)


**Events added (with provenance):**
- `2026-12-21` · Iran IRGC Navy · Strait of Hormuz shipping · WT · source: Al Jazeera 21 Dec / UKMTO warnings 255-257
- `2026-12-27` · Panama Canal Authority · Container / dry-bulk shipping · WT · source: ICIS 3 Dec / IntelliNews 7 Dec / PCA advisory 2 Dec
- `2026-12-23` · DRC (ARECOMS) · Cobalt / battery materials · WT · source: ARECOMS regulatory notice 17 Dec
- `2026-01-01` · Zimbabwe Presidency · Lithium concentrate export · WT · source: Polis Analysis 17 Dec
- `2026-12-18` · Transnet Port Terminals · Container shipping · W2T4 · source: Transnet statement 18 Dec / MSN South Africa 18 Dec
- `2026-12-03` · LyondellBasell · Ethylene / chemical · W1T1 · source: ChemNet 3 Dec / Goldman Sachs Industrials Conference 3 Dec
- `2026-12-20` · Iran IRGC Navy · Strait of Hormuz shipping · WT · source: UKMTO warning 257-26 / gCaptain 21 Dec
- `2026-12-15` · Iran IRGC Navy · Strait of Hormuz shipping · WT · source: UKMTO warning 253-26 / Haverell 21 Dec


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-12-18 · QatarEnergy · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-12-14 · Petronet LNG · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-12-18 · Turkish explosives supplier · Industrial / explosives — REJECTED: FM-class row needs wave 1/2/3; got ''


## 25 Dec · 00:07 UTC · Day 301

**Count:** 367 → 369 (+2)


**Events added (with provenance):**
- `2026-12-24` · UKMTO · Strait of Hormuz shipping · WT · source: UKMTO Warning 258-26 24 Dec 2026
- `2026-12-01` · Zimbabwe Presidency · Lithium / battery materials · WT · source: Mining Zimbabwe via Metal.com 17 Dec


## 28 Dec · 00:58 UTC · Day 304

**Count:** 369 → 371 (+2)


**Events added (with provenance):**
- `2026-12-27` · UKMTO · Shipping / crude oil / tankers · WT · source: UKMTO Warning 271-26
- `2026-12-26` · UKMTO · Shipping / crude oil / tankers · WT · source: UKMTO Warnings 268-26 / 270-26


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-12-23 · DRC (Mines Ministry) · Cobalt / battery materials → duplicates existing `2026-12-23 · DRC (ARECOMS) · Cobalt / battery materials`
- 2026-12-01 · Zimbabwe (Mines Ministry) · Lithium / battery materials → duplicates existing `2026-12-01 · Zimbabwe Presidency · Lithium / battery materials`


## 31 Dec · 02:34 UTC · Day 307

**Count:** 371 → 371 (+0)


**Events added:** none


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-12-14 · Petronet LNG · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-12-30 · Edison · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''
- 2026-12-16 · Zimbabwe Ministry · Lithium / battery materials — REJECTED: invalid indicator_class: 'Signal' (must be one of ['Analyst', 'Carrier-advisory', 'FM', 'Geopolitical', 'Industry', 'Insurance', 'NAVTEX', 'NOTAM', 'Regulatory', 'Reserve', 'Restart', 'Sanction'])


**Near-duplicates not counted (§5c — same incident already in ledger):**
- 2026-12-29 · UKMTO · Shipping / crude oil / tankers → duplicates existing `2026-12-27 · UKMTO · Shipping / crude oil / tankers`
- 2026-12-28 · UKMTO · Shipping / crude oil / tankers → duplicates existing `2026-12-27 · UKMTO · Shipping / crude oil / tankers`
- 2026-12-23 · DRC Ministry · Cobalt / battery materials → duplicates existing `2026-12-23 · DRC (ARECOMS) · Cobalt / battery materials`


## 1 Jan · 00:23 UTC · Day 308

**Count:** 371 → 372 (+1)


**Events added (with provenance):**
- `2026-12-10` · Iran PGSA · Shipping / Strait of Hormuz routing · WT · source: Iran PGSA X statement 10 Dec 2026; effective 1 Jan 2027


**Events rejected (validation failed → events-quarantine.csv, re-presented next run):**
- 2026-12-31 · Petronet LNG · LNG — REJECTED: FM-class row needs wave 1/2/3; got ''

