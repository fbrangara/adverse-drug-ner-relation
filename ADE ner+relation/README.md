# NER + Relation Annotation Project

This project demonstrates **medical text annotation** using **NER (Named Entity Recognition)** and **Relation Extraction**. The annotations were created with **Label Studio**.

---

## Project Overview

- **Goal:** Annotate drugs, dosages, adverse effects, routes, frequency, severity, error types, and phases in medical sentences.  
- **Data:** Clinical sentences from patient records (de-identified).  
- **Annotations:**  
  - **NER:** Drug, Dosage, Route, Frequency, Adverse_Effect, Severity, Error_Type, Phase  
  - **Relations:** e.g., Drug → Causes → Adverse_Effect, Occur_in Phase

---

## Folder Structure
ADE ner+relation/
│
├─ raw_data/
│ └─ adverse drug raw.csv # Original sentences
│
├─ annotated_data/
│ ├─ aderse drug effect.json # Label Studio JSON export
│ └─ adverse drug effect.csv # Label Studio CSV export
│
├─ screenshots/
│ ├─ NER.png # NER annotation screenshot
│ └─ relation.png # Relation annotation screenshot
│
└─ README.md

---

## Sample Annotations

**Sentence:**  
> Patient experienced severe nausea and dizziness after taking 50 mg Morphine IV twice daily; a wrong dose was recorded during administration phase.

**NER:**  
- **Drug:** Morphine  
- **Dosage:** 50 mg  
- **Route:** IV  
- **Frequency:** twice daily  
- **Adverse_Effect:** severe nausea and dizziness  
- **Error_Type:** wrong dose  
- **Phase:** administration phase  

**Relation:**  
- Morphine → **Causes** → severe nausea and dizziness  
- Wrong dose → **Occur_in** → administration phase  

---

## Screenshots

NER annotation example:  
![NER Example](screenshots/NER.png)

Relation annotation example:  
![Relation Example](screenshots/relation.png)

---

## How to Use

1. Download the `annotated_data` folder to see CSV/JSON exports.  
2. Open in **Label Studio** or any text editor to explore annotations.  
3. Refer to screenshots for visual guidance.

---

## Tools Used

- **Label Studio** – annotation  
- **CSV/JSON** – data storage and exports  

---

## Notes

- All patient data is **de-identified**.  
- Project is for **practice & demonstration purposes**.  
