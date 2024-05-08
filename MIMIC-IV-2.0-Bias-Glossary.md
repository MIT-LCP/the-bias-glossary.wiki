# Draft of the First Version for MIMIC-IV Version 2.0 🚀

## Bias Glossary Author Guide

### Prerequisites
Before contributing, review the General Glossary and Types of Bias in Medical Databases to determine if the related concept already exists. If it does not, create new entries, which can initially be left empty if necessary.

### Example Entry

#### Title
The title should clearly state the nature and location of the bias, its impact on accuracy, precision, delays, missing data, and other relevant effects.

#### Type
Specify the type of bias, such as measurement bias, MNAR (missing not at random), etc.

#### Short Description
Provide a one or two sentence summary of the bias, detailing the affected subgroups and any related disparities.

#### Main Description
Detail what the bias entailed, how it was identified, and its links to both short-term and long-term outcomes. This section can either introduce a new page or edit an existing one.

#### Keywords
Include searchable keywords to enhance the visibility and discoverability of the catalog entry.

### Review and Publish

Review the entry for accuracy and completeness before publishing.

## MIMIC-IV Glossary Examples

| Title                        | Type                 | Short Descriptions                                                               |
|------------------------------|----------------------|----------------------------------------------------------------------------------|
| SpO2 Accuracy/Precision      | Measurements         | Oxygen saturation from pulse oximeters showed greater variability among black patients. |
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

## Types of Bias in Medical Databases

### Measurement Bias
Measurement bias occurs when medical devices do not accurately reflect the biological signal of the patient, leading to a discrepancy between the device reading and the biological truth.

### Missing Not at Random (MNAR)
This refers to situations where the probability of data being missing is related to the missing values themselves, indicating a non-random pattern influenced by observed or unobserved variables.

### Treatment Allocation
This type of bias reflects decisions made by healthcare providers, potentially leading to disparities if the allocation process is not equitably managed across different subgroups.

### Treatment Documentation
This occurs when treatment data is not uniformly recorded across populations, often due to variances in health systems or clinical practices.

## General Glossary

### SpO2 Accuracy/Precision
**SpO2** stands for peripheral capillary oxygen saturation, measuring the level of oxygen-saturated hemoglobin in the blood relative to total hemoglobin.

**Linked Conditions:** Hidden hypoxemia  
**Linked Treatments:** Oxygen therapy, ICU admission for COVID patients.  
**Linked Databases:** MIMIC-IV, MIMIC-III, Emory Hospital, and Grady Memorial
