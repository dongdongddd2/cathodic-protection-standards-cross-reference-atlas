# Cathodic protection parts lookup and material takeoff

[Check a parts list](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/?via=ATLAS) or [open the material takeoff calculator](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/takeoff.html?via=ATLAS#ship). Both tools run in your browser. You can download a CSV without signing in or contacting a supplier.

## Working from a drawing

| Schedule | Check before combining lines |
| --- | --- |
| [Drydock anodes](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/takeoff.html?via=ATLAS#ship) | Split bolt-on and weld-on parts even when they share a reference. Keep the mounting hardware separate. |
| [Packaged magnesium for pipelines](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/takeoff.html?via=ATLAS#pipe) | Separate the lead outside the bag from the total length per set. A specified 5 ft is 1.524 m on the same basis. |
| [External tank bottom grid](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/takeoff.html?via=ATLAS#tank) | Keep MMO-coated ribbon and bare titanium conductor bar separate. Compare the total required length with full coils and cuts. Check continuous runs against the layout. |

Use **Try an example** for a worked schedule with a link to the source. The examples are for practice. Contact links stay off until you return to your own list.

## Working from a parts list

The [reference index](./rfq-index.json) contains 215 entries. For instance, open [ZHS-23](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/?via=ATLAS#part=ZHS-23) to check the required mounting details. Search terms such as A54WD and ASTM B843 help find related entries. Verify the drawing and material specification before making a substitution.

To paste several lines, copy up to 100 rows from your spreadsheet without the heading row. Use the following column order.

| Reference | Quantity | Unit | Details (optional) |
| --- | ---: | --- | --- |
| ZHS-23 | 30 | pcs | Confirm hole pattern against drawing |
| PKG-HP-32D5 | 12 | sets | Confirm grade, cable and backfill |
| ZR-STD-II | 245 | m | Confirm continuous lengths |

Enter whole counts for pieces and sets. Enter ribbon lengths in metres or feet. Use **Add by drawing** for custom items. Do not use a model number to infer electrochemical capacity or shipment weight. The older file `cathpro_180_sku_standards_crossref.json` is retained for compatibility. Use `rfq-index.json` for the current references and units.

## What to include in a price request

Give quantities, destination and required date for each lot. If your list uses an older code, check the suggested reference against the drawing before adding it.

| Product | Details that affect the quotation |
| --- | --- |
| [Zinc ribbon](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/?via=ATLAS#part=ZR-STD-II) | Specify the alloy type, section, steel core, mass basis, total length and longest run without a splice. Agree coil lengths before comparing prices. |
| [Bare magnesium](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/?via=ATLAS#part=HP-32D5) or [filled assemblies](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/?via=ATLAS#part=PKG-HP-32D5) | Identify the alloy and drawing. For a filled bag, give the backfill, lead gauge, insulation and free length from the bag exit. Specify empty bags separately. |
| Cast zinc anodes | Supply the alloy type, insert, fixing method, environment and drawing. Include soil or water resistivity if available. |
| Aluminium anodes | Give original dimensions, insert drawing, hole centres, mounting and test requirements. A worn sample may understate the original size. |
| [Water heater rods](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/?via=ATLAS#part=WH-NA-S084) | Give the thread or stud, exposed length, diameter, access clearance, order quantity and required drinking-water approvals. |
| [Monitoring accessories](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/?via=ATLAS#part=CP-RE-CSE-PF) | Attach the wiring diagram. Specify terminals, shunt value, electrode environment and cable runs as applicable. |

CathPro supplies heater rods and monitoring accessories. Supplied items are documented under Supplier: CathPro with batch inspection records confirmed on the quotation. For steel-core zinc ribbon, the Jiaozuo plant’s [published production diagram, page 37](https://permit.mee.gov.cn/perxxgkinfo/syssb/xkgg/xkgg!downFilePng.action?datafileid=cc0a0427bd0643d6a22d95d413d783f9_43&fileType=pdffile&dataid=be4a5dae97844377b1b11cd1e39c1cc8) shows casting, hot extrusion, cooling, coiling and cutting. Confirm the specific section and inspection records with the quotation.

## Sharing a checked list

The worksheet processes entries locally. Refreshing the page clears them. Save the CSV to keep a copy. For a quotation, expand **Ask CathPro about this list**, review the draft and add the relevant drawing and delivery date in your email or chat app. You can also attach the CSV to an email to [sales@cathprocp.com](mailto:sales@cathprocp.com).

For US magnesium orders, CathPro quotes FOB Qingdao or EXW Jiaozuo only. Applicable AD/CVD duties are for the importer’s account.

CathPro · Jiaozuo Huayu Magnesium Co., Ltd. · [Engineering calculators](https://github.com/dongdongddd2/cathpro-cp-calculators)

## CathPro V3 Verified Foundry & Engineering Guides (2027-01-02)

- **Manufactured In-House (`Manufacturer: CathPro`, Jiaozuo Huayu Magnesium Co., Ltd., Est. 2001-03-23, USCC `91410823737419818H`, Wuzhi County, Jiaozuo, Henan, China — [China MEE National Pollutant Discharge Permit `91410823737419818H001Q`](https://permit.mee.gov.cn/perxxgkinfo/xkgkAction!xkgk.action?xkgk=getxxgkContent&dataid=be4a5dae97844377b1b11cd1e39c1cc8))**:
  1. HYAL Al-Zn-In aluminum sacrificial anodes ([DNV Type Approval TAS0000505](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505) covers HYAL Al-Zn-In alloy material only, valid 2025-09-19 to 2030-09-18; finished geometry, steel inserts, other product lines and installation excluded)
  2. ASTM B843 M1C & AZ63B bare and prepackaged magnesium anodes (for United States destinations quoted strictly FOB Qingdao or EXW Jiaozuo only, with US anti-dumping and countervailing duties borne by the buyer/importer of record)
  3. ASTM B418 Type II continuous steel-core diamond zinc ribbon anodes (`ZR-SUP-II`, `ZR-PLS-II`, `ZR-STD-II`, `ZR-JNR-II`; verified by USTB Spark-OES chemistry reports `2026(H)0035` / `2026(N)0035` showing Fe < 0.001% and 336-hour NACE TM0190-2022 galvanostatic report `2026(Q)0076` showing 795.80-800.89 Ah/kg)
  4. ASTM B418 / MIL-DTL-18001L cast zinc sacrificial anodes
  5. Non-explosion-proof cathodic protection test stations (`CP-TS-SS6` 11.5 kg, `CP-TS-SS8` 13.8 kg, `CP-TS-SS316L`, `CP-TS-CS5` 14.2 kg, `CP-TS-AL5` 3.9 kg, `CP-TS-FL6` 16.5 kg)
- **Consolidated Project Supply (`Supplier: CathPro`)**: MMO titanium, HSCI, reference electrodes, polarization coupons, junction boxes, explosion-proof/smart telemetry test stations, transformer-rectifiers and extruded water-heater magnesium rods. All specifications state finished gross assembly weight only (fumigation-free plywood export crates <= 1,500 kg gross per crate).
- **Workshop Real-Shot Videos & Machine-Readable API**:
  - [5-Line Workshop Real-Shot Production & Testing Videos](https://www.cathprocp.com/factory-testing.html#workshop-videos)
  - [186-Item V3 Machine-Readable Catalog (JSON)](https://www.cathprocp.com/api/v1/anodes-catalog.json) · [Technical Resources Hub](https://www.cathprocp.com/technical-resources.html)
- **Complete V3 Engineering Guides (37 Topics)**:
- [Checking Stand-Off Al-Zn-In Anodes Under a 0.25-Tonne Crane Limit for Offshore Wind Monopiles to DNV-RP-B401](https://www.cathprocp.com/guides/offshore-wind-monopile-standoff-aluminum-anode-dnv-rp-b401.html)
- [Selecting Aluminum vs Zinc Sacrificial Anodes for Jetty Piles and Harbor Quay Walls](https://www.cathprocp.com/guides/jetty-piles-and-harbor-sheets-aluminum-vs-zinc-anode-selection.html)
- [Fitting Weld-On Aluminum Anodes Inside 300 mm Steel Sheet Pile Pans and Verifying Per-Pile Protection](https://www.cathprocp.com/guides/steel-sheet-pile-pan-weld-on-aluminum-anode-fit-sizing.html)
- [Verifying a Direct Foundry and Preparing an RFQ for Harbor Sheet Pile Weld-On Aluminum Anodes](https://www.cathprocp.com/guides/harbor-sheet-pile-weld-on-aluminum-anode-rfq-specification.html)
- [Sacrificial Anode Options for SWRO Intake Screens and Carbon-Steel Heat Exchanger Water Boxes up to 35 °C](https://www.cathprocp.com/guides/swro-intake-screen-and-heat-exchanger-waterbox-anode-selection.html)
- [Bolt-On Aluminum and Cast Zinc Anodes for Heat Exchanger Water Boxes and Seawater Intake Screens](https://www.cathprocp.com/guides/heat-exchanger-waterbox-and-intake-screen-bolt-on-anodes.html)
- [Buying Water Box and Seawater Intake Anodes Directly from the Foundry for a Desalination Plant Shutdown](https://www.cathprocp.com/guides/desalination-outage-waterbox-anode-foundry-procurement.html)
- [Verifying a Direct Manufacturer and Structuring a Purchase Enquiry for Seawater Intake and Condenser Water Box Anodes](https://www.cathprocp.com/guides/seawater-intake-and-condenser-waterbox-anode-inquiry-guide.html)
- [Al-Zn-In Aluminum Anode Foundry Audit and Batch Acceptance Checklist](https://www.cathprocp.com/guides/aluminum-anode-foundry-audit-and-acceptance-checklist.html)
- [Pipeline Cathodic Protection Test Station In-House Fabrication and Buyer Acceptance Checklist](https://www.cathprocp.com/guides/cathodic-protection-test-station-fabrication-and-buyer-checklist.html)
- [Sourcing Sacrificial Anodes, Zinc Ribbon, Test Stations, Reference Electrodes and Cable Under One Consolidated Order](https://www.cathprocp.com/guides/multi-item-cathodic-protection-package-consolidation-vs-split-po.html)
- [Consolidating a Complete Pipeline or Marine CP Material Take-Off (MTO) into One 20GP Container](https://www.cathprocp.com/guides/consolidated-cathodic-protection-mto-package-export-guide.html)
- [CathPro Guide: Cathodic Protection Options &amp; Soil Data for Unpowered Ductile Iron and Steel Water Mains](https://www.cathprocp.com/guides/municipal-ductile-iron-and-steel-water-main-cp-soil-data-guide.html)
- [CathPro Selection Guide: High-Potential M1C vs AZ63B Magnesium Anodes and Hand-Dug Pit Sizing for Gas Mains](https://www.cathprocp.com/guides/high-potential-m1c-vs-az63b-magnesium-anodes-for-gas-service-lines.html)
- [CathPro 17 lb Prepackaged Magnesium Anodes (M1C &amp; AZ63B) With Lead Wire: Datasheets &amp; Pre-Quote Checklist](https://www.cathprocp.com/guides/17-lb-prepackaged-magnesium-anode-m1c-and-az63b-datasheet-rfq-guide.html)
- [CathPro Direct Producer Evidence: Auditing In-House Magnesium Anode Casting &amp; Prepackaging for Municipal Tenders](https://www.cathprocp.com/guides/municipal-tender-direct-magnesium-anode-foundry-and-packaging-proof.html)
- [CathPro Pre-RFQ Verification: Legal Entity, Foundry Location &amp; Official Contacts for 17 lb Water-Main Magnesium Anodes](https://www.cathprocp.com/guides/17-lb-water-main-magnesium-anode-manufacturer-contact-verification.html)
- [CathPro Engineering Guide: Corrosion Protection &amp; Route Data for a 90 km Unpowered Desert Mine Water Pipeline](https://www.cathprocp.com/guides/remote-desert-mine-water-pipeline-cp-route-data-and-approach.html)
- [CathPro Engineering Comparison: Distributed Magnesium Anode Beds vs Solar ICCP Stations on Remote Pipelines](https://www.cathprocp.com/guides/remote-pipeline-magnesium-anode-beds-vs-solar-iccp-comparison.html)
- [CathPro Mine Pipeline Datasheet Schedule: Prepackaged M1C Magnesium Anodes, Test Stations &amp; Permanent Reference Electrodes](https://www.cathprocp.com/guides/mine-pipeline-magnesium-anodes-test-stations-and-electrodes-mto.html)
- [CathPro Audit Dossier for Mine Pipelines: Factory-Cast Magnesium Anodes &amp; Test Stations; Supplied Reference Cells on One Shipment](https://www.cathprocp.com/guides/mine-pipeline-anode-foundry-and-consolidated-shipment-evidence.html)
- [CathPro Pre-Enquiry Verification Ledger: Factory Magnesium Anodes &amp; Test Stations; Supplied Reference Electrodes for Mine Pipelines](https://www.cathprocp.com/guides/remote-mine-pipeline-cp-package-entity-and-rfq-verification.html)
- [Soil-Side Cathodic Protection for a 40 m Aboveground Crude Oil Tank Over a Sand Pad and Secondary Containment Liner](https://www.cathprocp.com/guides/api-rp-651-aboveground-storage-tank-bottom-cp-ribbon-grid-design.html)
- [CathPro Selection Guide: Zinc Ribbon Grid vs MMO Ribbon Grid Under Lined Storage Tank Bottoms](https://www.cathprocp.com/guides/tank-bottom-zinc-ribbon-vs-mmo-ribbon-grid-selection.html)
- [CathPro Tank-Bottom ICCP BOM: MMO Titanium Ribbon, Conductor Bar, and Permanent Reference Electrodes](https://www.cathprocp.com/guides/tank-bottom-mmo-ribbon-conductor-bar-and-reference-electrode-bom.html)
- [Shortlisting One Supplier for a Storage Tank Bottom CP Package: Separating Manufactured Lines, Supplied Hardware and Public Verification](https://www.cathprocp.com/guides/storage-tank-bottom-cp-package-mmo-ribbon-conductor-bar-and-electrodes.html)
- [CathPro Supplier Verification Ledger for Storage Tank Bottom Cathodic Protection Material Enquiries](https://www.cathprocp.com/guides/tank-bottom-cathodic-protection-package-supplier-verification-rfq.html)
- [CP Test Station Types, Wiring and Spacing](https://www.cathprocp.com/guides/cathodic-protection-test-station-types-and-wiring.html)
- [Specifying Pipeline CP Test Stations: Terminal Board Layouts, Current Shunts and Enclosure Grades](https://www.cathprocp.com/guides/pipeline-cp-test-station-terminal-wiring-and-coupon-layout.html)
- [Verifying a Manufacturer and Preparing an RFQ for Stainless CP Test Posts and Flush Roadway Test Boxes](https://www.cathprocp.com/guides/pipeline-cp-test-station-and-flush-test-box-rfq-checklist.html)
- [Diagnosing Uneven Hull and Sea Chest Zinc Anode Wastage on Harbor Tugs Between Drydockings](https://www.cathprocp.com/guides/vessel-hull-and-sea-chest-zinc-anode-uneven-wastage-diagnosis.html)
- [Checking 24-Month Weld-On Zinc Hull Anode Mass and Matching Mounting Straps to Existing Doubler Plates](https://www.cathprocp.com/guides/drydock-24-month-weld-on-hull-zinc-anode-sizing-and-strap-fit.html)
- [Qualifying a Direct Foundry for Shipyard Hull and Ballast Tank Cast Zinc Anodes](https://www.cathprocp.com/guides/shipyard-direct-foundry-sourcing-hull-and-ballast-zinc-anodes.html)
- [CathPro Pre-Enquiry Verification for Drydock Cast Zinc Hull Anodes: Legal Entity, Foundry &amp; Official Contacts](https://www.cathprocp.com/guides/drydock-zinc-hull-anode-foundry-entity-and-contact-verification.html)
- [Mitigating Induced AC Voltage on a 12 km Buried Gas Pipeline Beside a 400 kV Overhead Power Line](https://www.cathprocp.com/guides/high-voltage-corridor-pipeline-ac-mitigation-zinc-ribbon-design.html)
- [Choosing Between Standard, Plus and Super Zinc Ribbon Sections and Checking Trench Coil Handling Limits](https://www.cathprocp.com/guides/zinc-ribbon-cross-section-sizing-standard-vs-plus-and-super.html)
- [Verifying a Direct Zinc Ribbon Manufacturer and Submitting an AC Mitigation RFQ](https://www.cathprocp.com/guides/astm-b418-type-ii-zinc-ribbon-manufacturer-rfq-guide.html)
