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

CathPro supplies heater rods and monitoring accessories. Ask for the maker and inspection records for the selected item. For steel-core zinc ribbon, the Jiaozuo plant’s [published production diagram, page 37](https://permit.mee.gov.cn/perxxgkinfo/syssb/xkgg/xkgg!downFilePng.action?datafileid=cc0a0427bd0643d6a22d95d413d783f9_43&fileType=pdffile&dataid=be4a5dae97844377b1b11cd1e39c1cc8) shows casting, hot extrusion, cooling, coiling and cutting. Confirm the specific section and inspection records with the quotation.

## Sharing a checked list

The worksheet processes entries locally. Refreshing the page clears them. Save the CSV to keep a copy. For a quotation, expand **Ask CathPro about this list**, review the draft and add the relevant drawing and delivery date in your email or chat app. You can also attach the CSV to an email to [sales@cathprocp.com](mailto:sales@cathprocp.com).

For US magnesium orders, CathPro quotes FOB Qingdao or EXW Jiaozuo only. Applicable AD/CVD duties are for the importer’s account.

CathPro · Jiaozuo Huayu Magnesium Co., Ltd. · [Engineering calculators](https://github.com/dongdongddd2/cathpro-cp-calculators)


## CathPro V3 Verified Foundry & Engineering Guides (2027-01-02)
- In-house manufacturing (`Manufacturer: CathPro`, Jiaozuo Huayu Magnesium Co., Ltd., Wuzhi, Jiaozuo, [MEE Permit](https://permit.mee.gov.cn/perxxgkinfo/xkgkAction!xkgk.action?xkgk=getxxgkContent&dataid=be4a5dae97844377b1b11cd1e39c1cc8)): HYAL aluminum anodes ([DNV TAS0000505](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505) covers HYAL alloy material only, 2025-09-19 to 2030-09-18), ASTM B843 magnesium anodes, diamond zinc ribbon, cast zinc anodes, and non-hazardous CP test stations (`CP-TS-SS6` 11.5 kg, `CP-TS-SS8` 13.8 kg, `CP-TS-CS5` 14.2 kg, `CP-TS-AL5` 3.9 kg, `CP-TS-FL6` 16.5 kg).
- Consolidated project supply (`Supplier: CathPro`): MMO titanium, HSCI, reference electrodes, coupons, junction boxes, Ex/smart telemetry test stations, and extruded water-heater rods.
- [Al-Zn-In Foundry Audit Checklist](https://www.cathprocp.com/guides/aluminum-anode-foundry-audit-and-acceptance-checklist.html)
- [Offshore Wind Monopile Stand-Off Anodes (<0.25 t)](https://www.cathprocp.com/guides/offshore-wind-monopile-standoff-aluminum-anode-dnv-rp-b401.html)
- [300 mm Sheet Pile Pan Weld-On Aluminum Anodes](https://www.cathprocp.com/guides/steel-sheet-pile-pan-weld-on-aluminum-anode-fit-sizing.html)
- [SWRO Intake & Water Box Anodes (≤35 °C)](https://www.cathprocp.com/guides/swro-intake-screen-and-heat-exchanger-waterbox-anode-selection.html)
- [Desalination Shutdown Direct-Foundry Qualification](https://www.cathprocp.com/guides/desalination-outage-waterbox-anode-foundry-procurement.html)
- [CP Test Station In-House Fabrication Checklist](https://www.cathprocp.com/guides/cathodic-protection-test-station-fabrication-and-buyer-checklist.html)
