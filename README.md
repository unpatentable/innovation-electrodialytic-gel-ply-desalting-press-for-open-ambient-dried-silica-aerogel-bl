# Electrodialytic Gel-Ply Desalting Press for Open Ambient-Dried Silica Aerogel Blankets

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Advanced Building Materials](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=advanced-building-materials)

---

### Why We Invented This Technology
People in cold, hard-to-insulate homes suffer here: roughly 40 million EU residents report being unable to keep their home warm, and the UK alone has several million uninsulated solid-wall homes (both figures from memory, not checked in my search). Thin internal insulation is the only option that does not sacrifice scarce floor space, yet aerogel blanket costs about £21/m² against £5/m² for rock wool in an older UK review, and current vendor quotes range from about $20 to $150/m². Patents are only part of the cause: Aspen Aerogels holds blanket and process patents and, as I recall, won a US ITC exclusion order against Chinese importers around 2018 (my search did not confirm this), while supercritical drying is estimated at 40-80% of production cost. If nothing changes, these households keep paying for wasted heat and living with cold, damp and mould, which are linked to respiratory illness and excess winter deaths.

### The Innovation
## Abstract
This concept is an open, ambient-pressure route to fibre-reinforced silica aerogel blanket built around one new unit operation. Thin waterglass gel plies cast in fibre veils serve as the stagnant diluate compartment of a low-voltage electrodialysis press. The press strips sodium sulfate from the gel, regenerates the gelling acid and the alkali, and discharges no saline effluent. Sodium recovery measured in the catholyte becomes a physical batch-release number. Plies are hydrophobised and dried by published ambient-pressure chemistry, then laminated around an embedded hot-wire so each roll can report its own conductivity index. Process and passport are designed around Rogers' adoption attributes for replication by community-scale producers. Sub-20 mW/m·K is a design target, not a demonstrated result.

## Background & Prior Work
Commercial blankets rely largely on supercritical drying. Ambient-pressure drying (APD) is well published: surface silylation gives reversible drying shrinkage (Prakash et al., Nature 1995), and Schwertfeger et al. (1998) silylated waterglass hydrogels directly, the pores expelling water without solvent exchange. Sodium removal remains the awkward step for waterglass. Published options are a cation-exchange resin before gelation ([US 5,762,829](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5762829); [US 12,017,921](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12017921)), repeated water washing ([STAM 2008](https://www.tandfonline.com/doi/pdf/10.1088/1468-6996/9/3/035006)), or co-removal during silylation ([Bhagat et al.](https://www.researchgate.net/publication/223063271_Superhydrophobic_Silica_Aerogel_Powders_with_Simultaneous_Surface_Modification_Solvent_Exchange_and_Sodium_Ion_Removal_from_Hydrogels)). Each generates acid regenerant or saline wastewater.

From recall, electrodialysis of silicate sols and of laboratory silica gels is old art. Electrodialytic desalination of stagnant porous media between ion-exchange membranes is established for soil and masonry (Ottosen and co-workers, DTU). The present concept differs by making the fibre-reinforced gel ply itself the diluate compartment, looping the regenerated acid and alkali back into gelation, and using sodium closure as a release criterion.

## Competitive Landscape & Strategic Edge
Aspen Aerogels, Cabot, Armacell and several Chinese producers compete on plant scale, where solvent recovery and effluent treatment are centralised. Academic APD work optimises chemistry on monoliths and granules. Two blind spots follow. First, nobody designs the process for a light-industrial unit that has no trade-effluent consent, no pressure vessel and no analytical laboratory. Second, quality evidence is treated as a laboratory service rather than a property of the process and product. An electrochemical desalting step addresses both: it produces a salt-free gel and a verifiable mass-balance record, while regenerating its own reagents. That makes small, replicated plants credible to building-control and retrofit-funding bodies, a market incumbents' cost structure does not serve.

## Core Concept
**Architecture.** The blanket is built from 2–3 mm gel plies rather than one 10 mm casting. Diffusion time scales with thickness squared, so every later mass-transfer step is roughly 10–16 times faster and fits tray-scale equipment. Each ply is desalted in a filter-press electrodialysis cell, hydrophobised, dried at ambient pressure, and laminated four-high.

**Gel plies.** Commodity waterglass (SiO2:Na2O molar modulus about 3.3) is diluted and run into stirred sulfuric acid to pH 1.5–2, giving a metastable hydrosol at about 7 wt% SiO2. The pH is then raised to 4.5 ± 0.3 with a small waterglass addition. The sol is cast into a PET or glass fibre veil (30–80 g/m² per mm) on a tray. Gel time is expected to be minutes and must be tuned. Gelling on the acid side leaves few sodium-bearing silanolate sites and little soluble silicate to foul membranes. Per square metre and millimetre of ply the gel holds about 1.23 mol SiO2, 0.75 mol Na+ and 0.375 mol sulfate.

**Electrodialytic press (the central mechanism).** The cell sequence is:
- mixed-metal-oxide titanium anode;
- anolyte, 0.1–0.5 M H2SO4;
- anion-exchange membrane;
- gel ply;
- cation-exchange membrane;
- catholyte, 0.1 rising to about 1 M NaOH;
- stainless or nickel cathode.

Plies are clamped at light pressure, and electrodes can be shared back-to-back. Under a DC field, Na+ migrates through the cation membrane and meets cathodically generated OH-, forming NaOH. Sulfate migrates through the anion membrane and meets anodically generated H+, forming H2SO4. The gel is left with deionised pore water.

The charge requirement follows from Faraday's law: Q = F·n_Na ≈ 7.2 × 10^4 C per m² per mm, or 1.8 × 10^5 C/m² for a 2.5 mm ply. The starting control rule is:
1. Apply constant voltage of 8–15 V per cell with a current cap of 150–200 A/m².
2. Optionally pulse 60 s on, 10 s off to relax concentration polarisation.
3. Hold the electrolyte at or below 55 °C by recirculation.
4. Stop when sodium closure S_Na = (Na recovered in catholyte)/(Na dosed) ≥ 0.98 and current has fallen below 10% of the cap.

S_Na is read from catholyte conductivity and volume. At an assumed 50–70% current efficiency a ply takes roughly 30–40 minutes. Estimated energy is 1.5–3 kWh per m² of finished 10 mm blanket. Joule heat keeps the gel at 40–55 °C, so ageing occurs during desalting. Recovered acid gels the next batch. Recovered NaOH digests low-cost amorphous silica (rice-husk ash, silica fume) into fresh silicate, or is used as neutraliser.

**Hydrophobisation and drying (published chemistry).** Desalted plies on mesh spacers are immersed in hexamethyldisiloxane (HMDSO), 2–3 bath volumes, with 5–10 vol% trimethylchlorosilane or equivalent HCl as activator. Conditions are 50–70 °C for 1–4 h, following the Schwertfeger water-expulsion route. These are starting values to optimise. The endpoint is observable: the expelled aqueous phase collected in the sump should be at least 85% of the pore water. The acidic aqueous phase is reused as activator and never enters the electrochemical cell. Plies are dried at 60–80 °C and then 150 °C under inert or explosion-rated conditions, with HMDSO condensed and recycled.

**Lamination and self-measurement.** Four plies are stacked with staggered joints and bonded by a 5–10 g/m² hot-melt web or edge stitching inside a breathable facing. A 0.1 mm nickel wire, 0.3–0.5 m long, is laid at the mid-plane and terminated at selvedge tabs. A handheld driver applies 0.5–1 W/m for 30 s. The wire serves as its own resistance thermometer. The index is λ_hw = q/(4π·dΔT/d ln t), evaluated over 3–20 s. At 18 mW/m·K and 1 W/m the slope is about 4.4 K per ln-unit. Thermal penetration is about 3 mm at 20 s, inside the 5 mm half-thickness. λ_hw is a plant-calibrated index, anchored to EN 12667 measurements on reference samples. It is not a declared value.

**Open batch passport (civic layer).** Each roll carries a code linking to an open registry record holding:
- S_Na and current efficiency;
- expelled-water closure;
- areal density;
- λ_hw at production and at installation;
- the guarded-plate anchor results.

Registry statistics (mean plus k·s fractile estimates) tighten as records accumulate, so each adopter's data improves the evidence available to all. The design maps to Rogers' attributes:
- **Relative advantage:** lower cost and no effluent.
- **Compatibility:** commodity chemicals, filter-press hardware, existing test standards.
- **Complexity:** endpoints are three numbers.
- **Trialability:** a 0.25 m² bench cell.
- **Observability:** the passport, and a reading any installer can repeat.

**Optional embodiments.**
- **CO2 gelation.** Carbonate leaves through the anion membrane and is released as CO2 in the anolyte for reuse. Gel quality is unproven.
- **Electro-osmotic exchange of pore water for alcohol in the same press.** This is physically risky. Mobility mismatch at the solvent front can generate internal pressures of megapascal order, comparable to gel strength.

## Physics & Logical Feasibility
Ion migration, electrode reactions and membrane selectivity are standard electrodialysis. Na+ drift at 100–300 V/m is about 5–15 µm/s, so a 2.5 mm ply is crossed in minutes and the current cap is the rate limit. Mass balance closes: per mm·m² the anolyte gains 0.375 mol H2SO4 and the catholyte 0.75 mol NaOH, matching gelation demand. Per m² of 10 mm blanket the cathode evolves roughly 4–6 mol H2, about 0.1–0.15 m³, which needs ordinary forced ventilation. The sulfate system evolves oxygen at the anode; chloride must be excluded there.

Efficiency falls late in the run as depleted layers split water and anion membranes leak protons. This costs energy, not feasibility. APD springback of silylated waterglass gels is published. The thermal target (≤20 mW/m·K at 10 °C mean) rests on published APD performance and is unverified for this laminate.

## Implementation Readiness & Key Constraints
A development programme within $50,000 (estimate):
- 0.25 m² four-ply press with membranes, MMO anodes, DC supply and logging: about $10,000.
- Inerted drying oven with condenser and HMDSO still: about $10,000.
- Chemicals and veils: about $4,000.
- Hot-wire driver electronics: about $1,000.
- Accredited EN 12667 and ASTM C1728-type tests: about $8,000.
- Remainder for labour and contingency.

Suggested sequence:
1. Months 1–4: gel-time and desalting maps, covering S_Na against voltage, ply thickness and pulsing.
2. Months 5–8: silylation and drying optimisation, measuring density and shrinkage.
3. Months 9–14: laminate conductivity, hot-wire calibration, dust and water-uptake tests.
4. Months 15–24: publish the replication package and registry schema, then run a second-site replication.

Dependencies are membrane life in contact with gel, flammable-solvent handling competence, and access to an accredited thermal laboratory.

## Utility & Purpose
Solid-wall, listed and space-constrained homes often cannot take 60–100 mm of conventional internal insulation without losing floor area or disturbing fittings. A 10–20 mm blanket fits reveals, party-wall returns and room-in-roof slopes. Lowering its cost toward commodity levels makes it eligible for fuel-poverty retrofit budgets. Beneficiaries are low-income households, social landlords, community energy organisations and local manufacturers. The effluent-free step lets production sit in ordinary light-industrial premises. The passport gives funders and building control evidence they can audit without trusting a brand.

## Potential Applications & Impact
Immediate uses are internal wall insulation, window reveals and thermal-bridge strips, floor overlays and pipe lagging. The press is a general unit operation. It could desalt waterglass-derived gels for granulate, renders or boards, and it suits other gel chemistries that generate soluble salts, such as alginate or alumina gels. Reagent regeneration also couples naturally with silicate made from rice-husk ash or other waste silica, shortening supply chains in regions without silicate plants.

Self-measuring insulation has wider consequences. Rolls that report a conductivity index at installation and years later create open field-ageing datasets, which thin insulation currently lacks. Published replication also establishes prior art that keeps this route free for any producer.

## Market/Adoption Feasibility (If Applicable)
Indicative material cost for 10 mm blanket, estimated from commodity prices:
- silica and alkali make-up: about $1/m²;
- veils and facing: $2–3;
- HMDSO and activator make-up: $1.5–3;
- electricity: $0.5–1;
- membrane amortisation: under $0.5.

That totals roughly $6–9/m² before labour and capital, against retail prices several times higher. Electrodes, membranes and frames are standard water-treatment components. Barriers are solvent-safety compliance, product certification costs per producer, and installer confidence. Adoption is expected to start with social landlords and community retrofit groups, which can trial single rooms and publish the results.

## Risk & Counterarguments
- **Conductivity target.** APD blankets may land at 20–23 mW/m·K because of microcracks or ply interfaces. That would miss the target while remaining useful.
- **Desalting efficiency.** Efficiency may fall sharply in the polishing phase. Hydroxide leaking through the cation membrane could etch the adjacent gel face. Silica may foul membranes.
- **Rival desalting.** Thin plies also make plain water washing fast, so the press must justify itself on effluent, reagent recovery and metering.
- **Safety.** Hydrogen, HMDSO flammability and chlorosilane handling demand competent operators.
- **Hot-wire accuracy.** Readings on aerogel are geometry-specific and apparent, so they are unsuitable as declared values.
- **Regulation.** Pooled multi-site statistics are not currently accepted for declared conductivity.
- **Dust.** Dust release must be controlled.

## Open Questions & Future Research Directions
- What residual sodium and sulfate levels correlate with hydrophobic durability and conductivity drift?
- How does gel pH history during desalting affect pore-size distribution?
- Can bipolar-membrane stacks replace per-ply electrodes at scale?
- Can the activator be made chloride-free?
- How do ply interfaces affect through-thickness conductivity, and can they carry low-emissivity layers?
- How stable is the hot-wire index under moisture cycling, and can it detect wetting?
- Is CO2 gelation with electrodialytic CO2 recovery viable?
- Can the electro-osmotic exchange embodiment be made safe by graded solvent fronts?
- Can the registry feed pooled data into technical-assessment routes that building regulators accept?

## Novelty Threshold Justification
**Medium Novelty.** The closest art is conventional sodium removal for waterglass aerogels by resin, washing or co-removal ([US 5,762,829](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5762829); [Bhagat et al.](https://www.researchgate.net/publication/223063271_Superhydrophobic_Silica_Aerogel_Powders_with_Simultaneous_Surface_Modification_Solvent_Exchange_and_Sodium_Ion_Removal_from_Hydrogels)), plus electrodialytic desalination of soils and masonry and historic electrodialysis of silica gels (recall). Two searches returned no electrodialytic or electrokinetic desalting of aerogel gels or blankets; that is not proof of absence. Three elements are new:
- the fibre-reinforced gel ply serving as the stagnant diluate compartment of a press that regenerates gelling acid and alkali;
- sodium closure and expelled-water closure used as release criteria;
- a laminated-in hot-wire, distinct from the sealed pressure-sensing chip of [va-Q-check](https://www.va-q-tec.com/wp-content/uploads/Roland-Caps-2006-VIPs-for-Buildings-1.pdf).

## References & Prior Art Checks
From recall:
- Prakash, Brinker et al., Nature 374 (1995) 439.
- Schwertfeger, Frank, Schmidt, J. Non-Cryst. Solids 225 (1998) 24.
- Ottosen et al., electrodialytic soil remediation, Environ. Sci. Technol. (1997).
- Iler, The Chemistry of Silica (1979).
- Rogers, Diffusion of Innovations (2003).
- ASTM C1728; EN 12667.

Found by search:
- [US 5,762,829](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5762829)
- [US 12,017,921](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12017921)
- [STAM 9 (2008) 035006](https://www.tandfonline.com/doi/pdf/10.1088/1468-6996/9/3/035006)
- [Bhagat et al.](https://www.researchgate.net/publication/223063271_Superhydrophobic_Silica_Aerogel_Powders_with_Simultaneous_Surface_Modification_Solvent_Exchange_and_Sodium_Ion_Removal_from_Hydrogels)
- [Caps 2006, va-Q-check](https://www.va-q-tec.com/wp-content/uploads/Roland-Caps-2006-VIPs-for-Buildings-1.pdf)
- [MIT hot-wire study of granular aerogel](https://dspace.mit.edu/bitstream/handle/1721.1/103951/Gibson_Thermal%20and%20SI.pdf?sequence=3&isAllowed=y)

**Prior art searched:**
1. "electrodialysis sodium removal silica hydrogel waterglass aerogel ambient pressure drying salt-free washing ion exchange membrane". Used: STAM 2008; [KU Leuven APD route](https://lirias.kuleuven.be/retrieve/10132677-f1d6-4059-acc9-c7b5ef1c6220); [scalable APD paper](https://www.researchgate.net/publication/357915953_Scalable_and_robust_silica_aerogel_materials_from_ambient_pressure_drying). No electrodialysis hits.
2. "electric field assisted solvent exchange OR electrokinetic washing silica wet gel aerogel blanket electro-osmosis sodium ions". Used: US 5,762,829; US 12,017,921; Bhagat et al.; [US 12,227,425](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12227425). No electric-field hits.
3. "embedded hot-wire sensor built into insulation blanket in-situ thermal conductivity verification aerogel OR "vacuum insulation panel" va-Q-check". Used: Caps 2006; [Buildings 2025 embedded VIP sensing](https://doi.org/10.3390/buildings15162879); MIT hot-wire study.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/electrodialytic-gel-ply-desalting-press-for-open-ambient-dried-silica-aerogel-blankets)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-electrodialytic-gel-ply-desalting-press-for-open-ambient-dried-silica-aerogel-blankets)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-electrodialytic-gel-ply-desalting-press-for-open-ambient-dried-silica-aerogel-blankets)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Electrodialytic-Gel-Ply-Desalting-Press-for-Open-Ambient-Dried-Silica-Aerogel-Blankets.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Electrodialytic-Gel-Ply-Desalting-Press-for-Open-Ambient-Dried-Silica-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Electrodialytic-Gel-Ply-Desalting-Press-for-Open-Ambient-Dried-Silic.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/M4efCv0sMYhZR6yuXqVFK7ci-t9O1UxiKv-_XXbGjJ4)
- [View Implementation Guide on Arweave](https://arweave.net/8XtzYIzlabC28FeXFPGe-xw9noPHd7VGg6EoJVVQugk)

**Suggested Citation:**
> Unpatentable.org (2026). *Electrodialytic Gel-Ply Desalting Press for Open Ambient-Dried Silica Aerogel Blankets.* Defensive Publication Series.
> https://unpatentable.org/innovation/electrodialytic-gel-ply-desalting-press-for-open-ambient-dried-silica-aerogel-blankets

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Advanced Building Materials",
  "published": "2026-11-27",
  "arweave_main_tx": "M4efCv0sMYhZR6yuXqVFK7ci-t9O1UxiKv-_XXbGjJ4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "8XtzYIzlabC28FeXFPGe-xw9noPHd7VGg6EoJVVQugk",
  "value_unlocked": "$26B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
