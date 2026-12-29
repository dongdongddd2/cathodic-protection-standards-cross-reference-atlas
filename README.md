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

The [reference index](./rfq-index.json) contains 180 entries. For instance, open [ZHS-23](https://dongdongddd2.github.io/cathodic-protection-standards-cross-reference-atlas/?via=ATLAS#part=ZHS-23) to check the required mounting details. Search terms such as A54WD and ASTM B843 help find related entries. Verify the drawing and material specification before making a substitution.

To paste several lines, copy up to 100 rows from your spreadsheet without the heading row. Use the following column order.

| Reference | Quantity | Unit | Details (optional) |
| --- | ---: | --- | --- |
| ZHS-23 | 30 | pcs | Confirm hole pattern against drawing |
| HP-9D3 | 12 | sets | Confirm grade, cable and backfill |
| ZR-03 | 245 | m | Confirm continuous lengths |

Enter whole counts for pieces and sets. Enter ribbon lengths in metres or feet. Use **Add by drawing** for custom items. Do not use a model number to infer electrochemical capacity or shipment weight. The older file `cathpro_180_sku_standards_crossref.json` is retained for compatibility. Use `rfq-index.json` for the current references and units.

## Sharing a checked list

The worksheet processes entries locally. Refreshing the page clears them. Save the CSV to keep a copy. For a quotation, expand **Ask CathPro about this list**, review the draft and add the relevant drawing and delivery date in your email or chat app. You can also attach the CSV to an email to [sales@cathprocp.com](mailto:sales@cathprocp.com).

For US magnesium orders, CathPro quotes FOB Qingdao or EXW Jiaozuo only. Applicable AD/CVD duties are for the importer’s account.

CathPro · Jiaozuo Huayu Magnesium Co., Ltd. · [Engineering calculators](https://github.com/dongdongddd2/cathpro-cp-calculators)
