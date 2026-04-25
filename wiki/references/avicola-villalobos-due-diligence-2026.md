---
title: "Avícola Villalobos Group — corporate due diligence (April 2026 snapshot)"
category: reference
sources:
  - raw/articles/2026-04-25-bermuda-lisa-v-leamington-fraud-judgment.md
  - raw/articles/2026-04-25-delaware-lisa-v-mayorga-campero-stack.md
  - raw/articles/2026-04-25-florida-3ddca-villamorey-v-bdt-garnishment.md
  - raw/articles/2026-04-25-casoavicola-multi-jurisdiction-docket.md
  - raw/articles/2026-04-25-icij-paradise-papers-villalobos-cmi-nodes.md
  - raw/articles/2026-04-25-sociedad-info-villalobos-group-registries.md
  - raw/articles/2026-04-25-idb-invest-cmi-alimentos-tranches.md
  - raw/articles/2026-04-25-bic-tender-juicy-smelly-granja-los-pensamientos.md
  - raw/articles/2026-04-25-cicig-fcn-nacion-illicit-financing-felipe-bosch.md
  - raw/articles/2026-04-25-villalobos-operational-footprint-multi-source.md
  - raw/articles/2026-04-25-cmi-energia-green-bond-ringfence.md
  - raw/articles/2026-04-25-counterparties-supply-chain-multi-source.md
  - raw/articles/2026-04-25-bosch-gutierrez-governance-and-influence.md
  - raw/articles/2026-04-25-igss-maga-regulatory-snapshot.md
created: 2026-04-25
updated: 2026-04-25
tags: [due-diligence, avicola-villalobos, cmi, kyc, aml, esg, sanctions-screening, pep, beneficial-ownership, regulatory, litigation]
confidence: high
volatility: warm
verified: 2026-04-25
summary: "Master corporate due-diligence snapshot for the Avícola Villalobos Group as of April 2026. Combines registry data (NITs, LEI, escritura), beneficial-ownership chain (CMI ~75% / Villamorey ~25%), litigation map (Bermuda 2008 fraud finding ~USD 7M; Panama USD 51.6M dividend judgment + USD 70M criminal querella; Delaware FNC dismissal; Florida 3D DCA garnishment; Guatemala 2025 8th Civil ruling), capital stack (no public bond on the food side; ~USD 685-725M IDB-orchestrated DFI ecosystem; JPMorgan-led USD 190M to Campero Inc.), regulatory state (IGSS active; MAGA H5N1 contained; 2022 environmental criterio de oportunidad; MEM fuel-storage permit), labor/E&S exposure (BIC/IXIM Granja Los Pensamientos / Xinka FPIC concern), sanctions screen (negative across OFAC/EU/UK/UN/Engel/7031(c) as of 2026-04-25 but positive ICIJ Paradise Papers + 2018 CICIG illicit-financing case naming Felipe Bosch), and operational footprint across GT/SV/HN/CR."
---

# Avícola Villalobos Group — corporate due diligence (April 2026)

> Use this article as the integrated KYC / EDD reference. Each section links into the dedicated thematic article for source-level detail.

## 1. Identity and ownership

### Operating perimeter — Guatemala SAs

| Entity | NIT | Constituted | Function | Verified |
|---|---|---|---|---|
| Avícola Villalobos S.A. | **336211** | 1-Jul-1968 | Primary broiler; "Planta Procesadora del Sur" Sta. Lucía Cotzumalguapa | ✅ LEI 549300N0OTZFR9PV0L06 |
| Avícola Las Margaritas S.A. | **6795587** | 22-Feb-1993 | Second broiler facility | ✅ |
| Administradora de Restaurantes S.A. | **7801424** | 8-Mar-1995 | Owns POLLOLANDIA + CASA DEL POLLO REY brand SAs (25 trade names) | ✅ |
| Reproductores Avícolas S.A. | (NIT not pulled) | — | Breeder / hatchery | ⚠️ exists per directory; NIT pending |
| Alimentos para Animales S.A. | (NIT not pulled) | — | Masagua, Escuintla feed mill + Petersime hatchery | ⚠️ exists per CMI press; NIT pending |
| San José el Recuerdo S.A. | **4148606** | 15-Jun-1983 | Agricultural machinery rental, Escuintla; common-control marker | ✅ (NOT in casoavicola litigation perimeter) |
| Fideicomiso Avicola Villalobos | **18238939** | 4-Mar-1999 | Auxiliary financial intermediation trust | ✅ Avendaño-Galdamez bridge to Bermuda Leamington |
| Pollo Rey, S.A. | (NIT not pulled) | — | Brand/marketing entity (separate from Avicola Villalobos S.A.) | ⚠️ exists per directory; NIT pending |
| **Inversiones Torre Nova S.A.** | — | — | (Hypothesized real-estate SPV) | ❌ **NOT FOUND** in primary registries |
| **Agroprocesos Avícola S.A.** | — | — | (Hypothesized slaughter/processing entity, possibly Sanarate) | ❌ **NOT FOUND** in primary registries |
| **Escobio S.A.** | — | — | (Hypothesized finca SPV) | ❌ **NOT FOUND** in primary registries |

→ Three names from the original due-diligence query (Inversiones Torre Nova, Agroprocesos Avícola, Escobio) **did not surface** in Guatemalan registry searches in this round. Possible name variants worth searching: *Torrenova*, *Torres Nova*, *Agroprocesos Avícolas* (plural). Recommend a direct Registro Mercantil pull before relying on these names.

### Beneficial ownership chain

```
CMI Holding (~75%)                          Villamorey, S.A. (~25%)
     │                                                    │
     │                                                    ├── Panama Folio 9146 (1971), Av. Federico Boyd 51
     │                                                    │   Resident agent: Galindo, Arias & López
     │                                                    │
     │                                                    └── Bermuda 1987, addressed at 33 Calle 28-30 Zona 12 GT
     │                                                        ↳ Sole shareholder of Leamington Reinsurance Co. Ltd.
     │                                                              (Bermuda 1987, closed 7-Mar-2013)
     ▼
Grupo Avícola Villalobos (5 SAs named in casoavicola; +1 common-control SA + 1 trust)
                                                                     ▲
            BDT Investments Inc. ────────────────────────────────────│
            (Barbados, 21-Nov-2001, PwC nominee directors)           │
            ↑                                                        │
Lisa, S.A.  (Panama; dissident vehicle of Juan Arturo Gutiérrez Strauss)
```

### Controlling principals (Sept 2024 reorg)

| Person | Role |
|---|---|
| **Juan Luis Bosch Gutiérrez** | Chairman, CMI Holding |
| **Juan José Gutiérrez Mayorga** | President & Chairman, **CMI Foods** (Avícola Villalobos perimeter) |
| **Felipe Bosch Gutiérrez** | President & Chairman, CMI Capital |
| **Juan Arturo Gutiérrez (Strauss branch)** | Dissident shareholder via Lisa, S.A. |

See [[bosch-gutierrez-family-governance|Bosch-Gutiérrez governance]] for full directorships.

## 2. Litigation map (multi-jurisdictional)

| Jurisdiction | Case | Status (April 2026) | Loss potential |
|---|---|---|---|
| **Bermuda Sup. Ct.** | Lisa v. Leamington & Avicola Villalobos (1999-108-2001-79) | **Adjudicated 2008** — fraud against Leamington | ~USD 7M (paid? — open) |
| **Panama 11th Civil** | Lisa v. Villamorey (C. 117030-21) | Active enforcement | **USD 51.6M+** judgment unpaid |
| **Panama Anti-Corruption** | Cpt. 202300033850 (querella penal) | Admitted | **USD 70M** alleged; criminal exposure for Bosch personally |
| **Panama Anti-Corruption** | Cpt. 202200053278 (fraud) | Resolution 2186-22 active | USD 40M dividend diversion alleged |
| **Florida 3D DCA / SDFL / 11th Cir.** | Villamorey v. BDT (245 So.3d 909, 2018) | SDFL refiling 1:24-cv-21567 active | ~USD 13M garnishment |
| **Delaware Ch. + Sup. Ct.** | Lisa v. Mayorga / Campero reorganization | Dismissed on FNC 2009-2010 | Not adjudicated on merits |
| **Guatemala 8th Civil** | 01044-2017-00523 | 11-Jul-2025 ruling rejected prescription defense | (procedural) |
| **WIPO UDRP** | D2023-2465 | Domain takedown LOST by Avicola/CMI | (reputational) |
| **CIDH/IACHR** | Lisa-side complaint v. State of Guatemala | Pending | (reputational) |
| **Guatemala MP env.** | 2022 water-contamination | Resolved via criterio de oportunidad ~USD 35K | (closed) |

→ See [[bermuda-lisa-v-leamington-fraud-judgment|Bermuda judgment]], [[delaware-lisa-v-mayorga-campero-stack|Delaware case]], [[florida-3ddca-villamorey-v-bdt-garnishment|Florida 3D DCA]], [[casoavicola-multi-jurisdiction-docket|casoavicola docket index]].

## 3. Capital stack (food/poultry side)

The Avícola Villalobos / CMI Foods perimeter has **no public bond**. The IERL Bermuda USD 700M green bond (Apr 2021, Ba3/BB-/BB-) is **explicitly ring-fenced** to renewables and excludes poultry guarantors. See [[ierl-cmi-energia-green-bond-ringfence|IERL ring-fence]].

Food-side debt (publicly disclosed):

- **IDB Invest** (4 tranches 2018-2023, Category B): USD ~210M direct + ~USD 475M syndicated mobilization. Borrower of record on the 2022 and 2023 tranches: **CMI Alimentos Global S.L.** (Madrid, NIF B86106671). See [[idb-invest-cmi-alimentos-financing|IDB Invest CMI Alimentos]].
- **Proparco** USD 40M (Dec 2025) — explicitly poultry/pork.
- **JICA** co-signed Nov 2025.
- **CABEI / BCIE** USD 30M to COFINSA (CMI Capital financiera) — softer covenants.
- **JPMorgan-led** USD 190M syndicated loan to **Campero Inc.** (Delaware) — Feb 2024. Funds Pollo Campero US 100-restaurant expansion.

No Fitch / Moody's / S&P public corporate rating exists for CMI Alimentos or Avicola entities.

### Tax / state-procurement footprint
- Avícola Villalobos S.A. is **SAT solvente**; Guatecompras "NO ACTUALIZADO".
- 2,911 state contracts cumulative GTQ 66.5M.
  - **96% IRTRA** (worker-recreation institute commissaries) — GTQ 63.83M / 2,624 contracts.
  - 4% IGSS + INTECAP residual.
  - **No MINEDUC / INDECA / MIDES contracts** — Decree 31-2024 effectively excludes Pollo Rey from school-feeding.
- **Fideicomiso Avicola Villalobos** (NIT 18238939) is a separate auxiliary-financial-intermediation trust running alongside the operating SAs — relevant to BEPS / dividend-routing analysis.

## 4. Sanctions / PEP / AML screen (snapshot 2026-04-25)

| Database | Result |
|---|---|
| OFAC SDN | Negative |
| EU CFSP | Negative |
| UK OFSI | Negative |
| UN | Negative |
| US State Dept Engel List / Section 353 | Negative |
| Section 7031(c) (visa restrictions) | Negative |
| OpenSanctions PEP (family principals) | Negative |
| **ICIJ Paradise Papers** | **POSITIVE** — Leamington (Bermuda); Villamorey (Bermuda); BDT (Barbados); Juan Luis Bosch (Multi-Flour International Corp., Barbados 2011); Felipe Bosch (separate node) |

### Adverse media (high credibility)

- **2018 CICIG illicit-financing case** (FCN-Nación / Jimmy Morales 2015 campaign): **Felipe Bosch Gutiérrez** named for Q2.415M anonymous donations routed via **Novaservicios** payment vehicle. Public "Fue por Guatemala" April 2018 apology = de facto admission. Case open but stalled post-CICIG departure (Sept 2019). See [[cicig-fcn-nacion-illicit-financing|CICIG case]].
- **2008 Bermuda Sup. Ct. fraud finding** against Leamington Reinsurance — see [[bermuda-lisa-v-leamington-fraud-judgment|Bermuda judgment]].
- **Liga Pro Patria** documented as DC lobbying vehicle anti-CICIG / pro-FCN-Nación per Prensa Comunitaria + Insight Crime.

### Net assessment (snapshot)

No transaction prohibition under current US/EU/UK/UN designations. **Enhanced Due Diligence is warranted** based on: positive Paradise Papers placements, multi-jurisdiction adverse litigation, the 2008 Bermuda fraud finding, and the 2018 CICIG charging record. Compliance cadence: re-screen quarterly.

## 5. Regulatory state

- **IGSS active patrono** confirmed via 20-Apr-2026 IGSS preventive-health campaign for 600+ Avícola Villalobos S.A. workers at one site — no contribution-arrears signal.
- **MAGA / VISAR / PROSA**: registered farms; subject to 2015 biosecurity manual; H5N1 Feb 2023 wild-bird detection at aldea Motagüilla, El Quetzalito, Puerto Barrios, Izabal — biosecurity perimeter held; Guatemala self-declared HPAI-free.
- **MEM hidrocarburos**: depósito de consumo propio permit at Patulul, Suchitepéquez farm (km 117 Cocales-Patulul), vigente 30-Jan-2023.
- **MARN**: 2022 water-contamination resolved via criterio de oportunidad ~USD 35K; bulk to AMSA. Company **admitted responsibility**. EIA filings not retrievable via public web in this round.
- **USDA FSIS Foreign Plant Approval**: **No GT plant on the eligible list** — Guatemala does not currently export poultry to the US (contrast HN CADECA which is APHIS/FSIS-inspected).

## 6. Labor / E&S

- **March 2024 BIC/IXIM "Tender, juicy and… smelly?"** report names **Granja Los Pensamientos** farm and Xinka Indigenous Peoples FPIC concern, river poisoning, odor / fly / health complaints. Adversarial source — but corroborated by IDB Invest's own project page acknowledgment. **No formal MICI complaint filed** as of 2026-04-25. See [[granja-los-pensamientos-xinka-fpic|Granja Los Pensamientos]].
- **No specific labor union** named at Avicola Villalobos plants in public sources.
- **No CAFTA-DR Chapter 16** labor petition naming CMI/Pollo Rey.
- **CMI Alimentos does not publish a standalone GRI-aligned sustainability report** (CMI Capital does — itself a disclosure-gap finding).
- 2025 GT minimum wage (agricultural EC1): Q3,843.55/month (~USD 494) per Acuerdo Gubernativo 264-2024.

## 7. Operational footprint (full table)

| Country | Function | Location | Capacity / investment |
|---|---|---|---|
| GT | Broiler (verified GPS) | El Tejar, Chimaltenango | 14.6563/-90.7967; cluster |
| GT | Broiler | Patulul, Suchitepéquez (km 117 Cocales) | MEM fuel-storage permit; "vigente" 2023 |
| GT | Broiler "sustainable" | Taxisco, Santa Rosa | USD 14M; 3M/yr Phase 1, 7M/yr Phase 2 |
| GT | Broiler | Chiquimulilla, Santa Rosa | USD 8.1M; 500K housed |
| GT | Solar farm | Oratorio, Santa Rosa | 70% solar self-supply |
| GT | Feed + hatchery hub | Masagua, Escuintla | 25 t/hr; Petersime BioStreamer HD (Nov 2016) |
| GT | Broiler | La Democracia, Escuintla (Granja Melrose III) | km 88.5 |
| GT | Broiler | Palín, Escuintla (Granja Asturias) | km 34.5 |
| GT | Slaughter plant | Sta Lucía Cotzumalguapa, Escuintla (Planta del Sur) | 2-shift |
| GT | Plant | Sanarate, El Progreso | (likely Agroprocesos Avícola if confirmed) |
| GT | Distribution | San Raymundo, Boca del Monte | — |
| GT | Operating site | Santa Cruz Verapaz, Alta Verapaz | — |
| GT | HQ + admin | Guatemala City Z11/Z12 + Amatitlán | Centro Empresarial Torre I (HQ) |
| **SV** | Plant (Pollo Indio) | Zapotitán, Ciudad Arce, La Libertad | USD 7M; 800+ employees |
| **HN** | CADECA — fully integrated | Tegucigalpa + N. HN | 39.5M birds/yr; ~46% national share; APHIS/FSIS; distributes BK + KFC franchises |
| **CR** | Plant (Pollo Rey/Granjero/Pollolandia) | Turrúcares, Alajuela (post-2023 fire) | USD 80M expansion programme; >20% national share |

See [[avicola-villalobos-operational-footprint|operational footprint article]].

## 8. Counterparties

- Genetics: **Aviagen Ross 308 AP** (named CMI customer GT/SV)
- Hatchery equipment: **Petersime** BioStreamer HD (Masagua, Nov 2016)
- Feed: in-house **Aliansa + Nutriansa**; external: **Cargill / Agribrands**
- Retail: **Walmart Centroamérica** family + 710 **Casa de Pollo Rey** microfranchise GT
- Captive QSR: **Pollo Campero, Don Pollo, Pollolandia, Pollo Granjero**
- **HN CADECA distributes BK + KFC franchises in Honduras** — meaningful US-QSR-franchise channel partner
- Public-sector dominant buyer: **IRTRA** (96% of state-revenue)

## 9. Open items / recommended next steps

1. **Direct Registro Mercantil pull** for: Reproductores Avícolas, Alimentos para Animales, Pollo Rey S.A. (NITs and registered addresses).
2. **Registry confirmation or rebuttal** of: Inversiones Torre Nova S.A., Agroprocesos Avícola S.A., Escobio S.A. — all three did not surface in this round under the names as given.
3. **Panama Registro Público** filings for: Lisa S.A.; Financiera Villamorey S.A. (Folio 216343); Multi-Flour International Corp. (Barbados).
4. **Direct MARN EIA pull** by farm — current public web returns 404/403.
5. **TSE Guatemala campaign-finance disclosures** under Decreto 26-2016 — direct TSE database query for Bosch-Gutiérrez / CMI-affiliated donations beyond the 2018 CICIG case.
6. **UFM Board of Trustees** roster confirmation.
7. **MICI** (IDB accountability mechanism) docket monitoring — for any CMI Alimentos complaint.
8. **WOAH** disease-status verification at next reporting cycle.
9. **Quarterly sanctions re-screen** (next: 2026-07-25).

## See also

- [[pollo-rey-and-avicola-villalobos|Pollo Rey / Avícola Villalobos]]
- [[villamorey-lisa-bdt|Villamorey / Lisa / BDT chain]]
- [[cmi-corporation|CMI]]
- [[cmi-offshore-structure-and-political-influence|CMI offshore structure]]
- [[bosch-gutierrez-family-governance|Bosch-Gutiérrez governance]]
- [[idb-invest-cmi-alimentos-financing|IDB Invest CMI Alimentos]]
- [[ierl-cmi-energia-green-bond-ringfence|IERL ring-fence]]
- [[granja-los-pensamientos-xinka-fpic|Granja Los Pensamientos / Xinka]]
- [[bermuda-lisa-v-leamington-fraud-judgment|Bermuda 2008 fraud judgment]]
- [[cicig-fcn-nacion-illicit-financing|2018 CICIG illicit-financing case]]
- [[avicola-villalobos-operational-footprint|Operational footprint]]

## Sources

(All as listed in frontmatter; see individual raw articles for primary URLs.)
