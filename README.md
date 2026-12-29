# Pharmulate

Pharmacy calculations with every step shown.

**Live site:** https://manavpatelpharm01.github.io/pharmacy-calc/

Created by Manav and Krutarth.

> **Status:** the formulas and doses have not yet had a full pharmacist review.
> Use Pharmulate for study and double-checking only. Have a pharmacist verify any result before using it for patient care, and follow the current product label.

## What it does

Pharmulate is a free website with 51 pharmacy calculators. Each one shows the answer and the working behind it. It works on phones and computers, in light and dark mode.

- Search, or browse by section. On a phone, tap the three-line menu.
- Star the calculators you use most.
- Copy a result with its working.
- Many lab fields accept both US and SI units.
- Send a correction or idea from the Suggestions tab.

## Calculators

| Section | Calculators |
|---|---|
| **Dosing** | Child antibiotic dose, dose from mg/kg, amount to give, body surface area dose, quantity to dispense, days' supply, insulin days' supply, eye or ear drops days' supply, corticosteroid conversion, opioid morphine equivalents, drug taper schedule, GLP-1 pen clicks, pediatric exam rules |
| **IV and infusions** | Flow and drip rate, dose to pump rate, pump rate to dose, infusion time left, heparin bolus and rate, reconstitution, parenteral nutrition calories |
| **Compounding** | Dilution (C1V1 = C2V2), alligation, percent and ratio strength, ingredient to weigh, aliquot method, isotonicity (E-value), mEq/mmol/mg, osmolarity, specific gravity, suppository base |
| **Kidney, body and labs** | Creatinine clearance, eGFR (CKD-EPI 2021), ideal weight/adjusted weight/BMI, corrected calcium, corrected phenytoin, anion gap, corrected sodium, absolute neutrophil count, LDL cholesterol |
| **Pharmacokinetics** | Loading dose, maintenance dose, half-life from clearance, two levels and time to target, vancomycin AUC |
| **Conversions** | Weight, volume, temperature |
| **Business and evidence** | Markup and margin, inventory turnover, number needed to treat |
| **Misc** | Compounding formula (type a formula such as `1% hydrocortisone powder, 20% glycerin in Glaxal Base, 100 g`) |

## Checking a prescribed dose

**Child antibiotic dose** compares a prescribed dose with the usual range for 12 antibiotics sold as liquids in Canada, for children 3 months and older with normal kidney function. Linezolid is listed for information only.

| Card | Meaning |
|---|---|
| Green | Within the usual range (up to 1% low is allowed for rounding) |
| Amber | Above the range by 2% or less, or below the range |
| Red | More than 2% above the range, or over the maximum |

Two regimens show amounts only and do not check a prescribed dose: amoxicillin-clavulanate for ear infection, and the usual 5-day azithromycin course.

**Dose from mg/kg** works for any drug. It compares a prescribed dose in mL or mg with the maximum you enter. Green there means only that the dose is not over that maximum.

## Limits to know about

- It does not know the patient, the product or your local protocol.
- It does not check allergies, interactions, or whether a drug is right for the condition.
- Sources disagree on some antibiotic maximums. The calculator warns when a dose passes the lower one.
- GLP-1 pen click counts are unofficial estimates. The manufacturers say not to count clicks.
- The compounding calculators do the math only. They do not check compatibility, stability or beyond-use dates.
- The taper calculator lays out the plan you enter. It does not judge whether the taper is safe.

## Main sources

- **Child antibiotics:** [Canadian Paediatric Society, drug shortages](https://cps.ca/documents/position/managing-critical-drug-shortages), [skin and soft tissue infections (2026)](https://doi.org/10.1093/pch/pxag060), [RxFiles, acute otitis media](https://www.rxfiles.ca/RxFiles/uploads/documents/Newsletter-AOM.pdf) and Health Canada product monographs. The full list is inside the calculator.
- **Opioid equivalents:** CDC 2022 prescribing guideline
- **Kidney function:** Cockcroft-Gault and CKD-EPI 2021
- **Ideal weight:** Devine
- **Corrected phenytoin:** Winter-Tozer
- **Vancomycin AUC:** two-level first-order method

Drug information changes. The child antibiotic, pen brand and recall information dates from December 2026.

## Privacy

- Numbers typed into the calculators stay in your browser.
- Starred calculators are saved only in your browser.
- Suggestions are sent through [Formspree](https://formspree.io) to the site owners. Do not include patient names or details.
- Two fonts load from Google Fonts.

## Running it

The whole site is one file, `index.html`. There is nothing to install or build. Open the file in a browser.

The calculators also work offline. The Suggestions form needs an internet connection.

## Updating the live site

1. Upload the new file to this repository, named exactly `index.html`.
2. Commit the change.
3. Wait a few minutes for GitHub Pages to update, then refresh the page.

## Reporting a mistake

Use the **Suggestions** tab on the site. Tell us which calculator it was, the numbers you entered, the answer you got and the answer you expected.
