# Review report

Run: 2026-12-14T11:34:34+00:00 | extractor: fixture | model: none | input: data\provided

## At a glance

- Documents: 8 loaded, 0 failed to load
- Records: 37 (pending_review: 37)
- Needs review: 16 | clean: 21 | no lines or failed: 0
- Unit price confidence: high 33, medium 0, low 4
- Conflicts across suppliers: 4 | duplicate quotations: 1

## Look at these first

| Record | Document | Product | Unit price | Currency | Overall | Why |
|---|---|---|---|---|---|---|
| b4f06b0088b82346:1 | scan_02_lowres_fax_andina_p1.png | Dolostop 500 |  | USD | 0.00 | price_per_uom: model could not read this field |
| 4aa7156d0ec5a78a:1 | scan_03_glare_partial_andina_p1.jpg | Dolostop 500 |  | USD | 0.00 | price_per_uom: model could not read this field; units_per_pack: not stated; uom: model could not read this field |
| 4aa7156d0ec5a78a:2 | scan_03_glare_partial_andina_p1.jpg | Amlodin 5 |  | USD | 0.00 | price_per_uom: model could not read this field; units_per_pack: model could not read this field; uom: model could not read this field |
| 4aa7156d0ec5a78a:3 | scan_03_glare_partial_andina_p1.jpg | Losandina 50 |  | USD | 0.00 | price_per_uom: model could not read this field; uom: model could not read this field |
| 4aa7156d0ec5a78a:4 | scan_03_glare_partial_andina_p1.jpg |  | 0.345 | USD | 0.00 | product_name: model could not read this field; units_per_pack: not stated |
| 4aa7156d0ec5a78a:5 | scan_03_glare_partial_andina_p1.jpg |  | 0.0074 | USD | 0.00 | product_name: model could not read this field |
| 4aa7156d0ec5a78a:6 | scan_03_glare_partial_andina_p1.jpg |  | 0.412 | USD | 0.00 | product_name: model could not read this field; units_per_pack: not stated |
| 5c5052680619c7ff:2 | RE_RFQ-2026-0244_Novara_quotation.eml | Zincora 20 | 0.0155 | EUR | 0.95 | unit price derived, not stated |
| 90f81083fbf682d1:1 | sanova_offer_export_2026-08-03.json | Sanotri-TLD | 0.035 | EUR | 0.95 | unit price derived, not stated |
| 90f81083fbf682d1:2 | sanova_offer_export_2026-08-03.json | Sanofour Kit | 0.01253 | EUR | 0.95 | unit price derived, not stated |
| 90f81083fbf682d1:3 | sanova_offer_export_2026-08-03.json | Sanodip 5 | 0.0104 | EUR | 0.95 | unit price derived, not stated |
| 59ff62da1c113cfb:1 | ubuntu_health_price_list_Q3-2026.json | Panadel 500 | 0.0415 | ZAR | 0.95 | tiered pricing; lowest-quantity tier shown |
| 59ff62da1c113cfb:2 | ubuntu_health_price_list_Q3-2026.json | Ubucef 1 g | 17.8 | ZAR | 0.95 | tiered pricing; lowest-quantity tier shown |
| 59ff62da1c113cfb:3 | ubuntu_health_price_list_Q3-2026.json | Misotab 200 | 1.6125 | ZAR | 0.95 | tiered pricing; lowest-quantity tier shown |
| 59ff62da1c113cfb:4 | ubuntu_health_price_list_Q3-2026.json | Ubuglar 100 | 122.4 | ZAR | 0.95 | tiered pricing; lowest-quantity tier shown |
| 5c5052680619c7ff:1 | RE_RFQ-2026-0244_Novara_quotation.eml | Azimax 250 | 0.134 | EUR | 1.00 | price_per_uom corrected in the document from 0.128 to 0.134 |

## Same product, more than one supplier

| INN | Strength | Form | Suppliers | Currencies | Units/pack | Unit prices | Note |
|---|---|---|---|---|---|---|---|
| amlodipine | 5 mg | tablet | FARMACEUTICA ANDINA S.A.S., Sanova Laboratories Pvt. Ltd. | USD, EUR | 30, 30 | 0.0128, 0.0104 | not directly comparable: different currencies, no FX applied |
| amoxicillin+clavulanic acid | 500 mg / 125 mg | tablet | Mekong Pharma JSC, Zenith Pharma Laboratories Ltd. | USD, USD | 20, 14 | 0.0715, 0.0642 | same currency and unit; unit prices differ by 11% |
| dolutegravir+lamivudine+tenofovir | 300 mg / 300 mg / 50 mg | tablet | Mekong Pharma JSC, Sanova Laboratories Pvt. Ltd. | USD, EUR | 30, 90 | 0.0428, 0.035 | not directly comparable: different currencies, no FX applied |
| paracetamol | 500 mg | tablet | FARMACEUTICA ANDINA S.A.S., Ubuntu Health Manufacturing (Pty) Ltd | USD, ZAR | 20, 1000 | 0.0091, 0.0415 | not directly comparable: different currencies, no FX applied |

## Same quotation, more than one file

| Supplier | Reference | Files | Matched lines | Agreements | Disagreements |
|---|---|---|---|---|---|
| FARMACEUTICA ANDINA S.A.S. | FA-COT-2026-118 | farmaceutica_andina_proforma_FA-COT-2026-118.pdf, scan_02_lowres_fax_andina_p1.png, scan_03_glare_partial_andina_p1.jpg | 16 | 98 | 0 |

## Clean records

| Record | Document | Product | Unit price | Currency | Overall |
|---|---|---|---|---|---|
| 5c5052680619c7ff:3 | RE_RFQ-2026-0244_Novara_quotation.eml | Dexafar 4 mg/mL | 0.41 | EUR | 1.00 |
| cf997f36011e41d9:1 | farmaceutica_andina_proforma_FA-COT-2026-118.pdf | Dolostop 500 | 0.0091 | USD | 1.00 |
| cf997f36011e41d9:2 | farmaceutica_andina_proforma_FA-COT-2026-118.pdf | Amlodin 5 | 0.0128 | USD | 1.00 |
| cf997f36011e41d9:3 | farmaceutica_andina_proforma_FA-COT-2026-118.pdf | Losandina 50 | 0.0205 | USD | 1.00 |
| cf997f36011e41d9:4 | farmaceutica_andina_proforma_FA-COT-2026-118.pdf | Amoxidina 250/5 | 0.345 | USD | 0.85 |
| cf997f36011e41d9:5 | farmaceutica_andina_proforma_FA-COT-2026-118.pdf | Enalten 10 | 0.0074 | USD | 1.00 |
| cf997f36011e41d9:6 | farmaceutica_andina_proforma_FA-COT-2026-118.pdf | Salbudina 2/5 | 0.412 | USD | 0.85 |
| 95f7ba55bd8f0201:1 | mekong_pharma_quotation_MKP-2026-0812.pdf | Mekamox 500/125 | 0.0715 | USD | 1.00 |
| 95f7ba55bd8f0201:2 | mekong_pharma_quotation_MKP-2026-0812.pdf | Vermaben 400 | 0.0223 | USD | 1.00 |
| 95f7ba55bd8f0201:3 | mekong_pharma_quotation_MKP-2026-0812.pdf | Salvent HFA | 1.42 | USD | 1.00 |
| 95f7ba55bd8f0201:4 | mekong_pharma_quotation_MKP-2026-0812.pdf | Mekatri 300/300/50 | 0.0428 | USD | 1.00 |
| 95f7ba55bd8f0201:5 | mekong_pharma_quotation_MKP-2026-0812.pdf | Ferrofol 60/0.4 | 0.00485 | USD | 1.00 |
| b4f06b0088b82346:2 | scan_02_lowres_fax_andina_p1.png | Amlodin 5 | 0.0128 | USD | 0.90 |
| b4f06b0088b82346:3 | scan_02_lowres_fax_andina_p1.png | Losandina 50 | 0.0205 | USD | 0.90 |
| b4f06b0088b82346:4 | scan_02_lowres_fax_andina_p1.png | Amoxidina 250/5 | 0.345 | USD | 0.85 |
| b4f06b0088b82346:5 | scan_02_lowres_fax_andina_p1.png | Enalten 10 | 0.0074 | USD | 0.90 |
| b4f06b0088b82346:6 | scan_02_lowres_fax_andina_p1.png | Salbudina 2/5 | 0.412 | USD | 0.85 |
| af58102dce89e36c:1 | zenith_pharma_quotation_ZPL-Q-2026-4471.json | Zenamox 500/125 | 0.0642 | USD | 1.00 |
| af58102dce89e36c:2 | zenith_pharma_quotation_ZPL-Q-2026-4471.json | Artezen-20/120 | 0.0398 | USD | 1.00 |
| af58102dce89e36c:3 | zenith_pharma_quotation_ZPL-Q-2026-4471.json | Metzen XR 1000 | 0.0215 | USD | 1.00 |
| af58102dce89e36c:4 | zenith_pharma_quotation_ZPL-Q-2026-4471.json | Oxyzen 10 IU/mL | 0.128 | USD | 1.00 |
