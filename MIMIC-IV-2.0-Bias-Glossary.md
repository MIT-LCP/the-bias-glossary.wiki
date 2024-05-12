# Draft of the First Version for MIMIC-IV Version 2.0 🚀

## MIMIC-IV Glossary Examples

| Title                        | Type                 | Short Descriptions                                                               |
|------------------------------|----------------------|----------------------------------------------------------------------------------|
| [Impact of Race in Pulse Oximetry Measurements](https://github.com/MIT-LCP/the-bias-glossary/wiki/Pulse-oximeter-measurements)| Validity of data points         | Pulse oximeter saturation measurement showed greater variability for a given blood Spo2 level in patients who self-identified as Black, followed by Hispanic, Asian, and White.
| Glucose Readings             | Measurements         | Male, Black, and Hispanic, English proficient patients had slightly higher chances of subsequent glucose readings. |
| Oxygen Therapy Disparity     | Treatment Allocation |                                                                                  |
| Lactate Measurement          | MNAR                 | General trends observed in patients with a lactate measurement.                  |

### Detailed Example: MIMIC-IV SpO2 Accuracy/Precision

Oxygen saturation from pulse oximeters (SpO2) showed significant variability among black patients.

**Cohort:** ICU Patients with both SaO2 and SpO2 measured within 5 minutes of each other.  
**Adjusted Covariates:** Age, sex, SOFA score.  
**Linked Conditions:** Hidden hypoxemia.  
**Linked Databases:** MIMIC-III, eICU-CRD, Emory Healthcare, and Grady Memorial.

**Reference:**  
Wong A, Charpignon M, Kim H, et al.: Analysis of discrepancies between pulse oximetry and arterial oxygen saturation measurements by race and ethnicity and association with organ dysfunction and mortality. JAMA Netw Open 2021.



## General Glossary

### SpO2 Accuracy/Precision
**SpO2** stands for peripheral capillary oxygen saturation, measuring the level of oxygen-saturated hemoglobin in the blood relative to total hemoglobin.

**Linked Conditions:** Hidden hypoxemia  
**Linked Treatments:** Oxygen therapy, ICU admission for COVID patients.  
**Linked Databases:** MIMIC-IV, MIMIC-III, Emory Hospital, and Grady Memorial
