# UK MOT Pass Prediction

Supervised machine learning project predicting MOT test outcomes from vehicle characteristics

## Research Question

Can a vehicle's MOT test outcome be predicted using observable vehicle characteristics (make, age, mileage, fuel type, engine size) known prior to the inspection?

## Data Source

Publisher: Driver and Vehicle Standards Agency  
Dataset: MOT testing data results extracts (2025)  
Source: https://open.data.dvsa.gov.uk/mot-anonymised/index.html  
Licence: Contains information licensed under the Open Government Licence v3.0.  

Data is not committed to this repository. See data/README.md for download instructions.

## Approach

This project focuses on initial tests for Class 4 vehicles (cars and light passenger vehicles) in January 2025. 
Retests are excluded, since they occur after rectification and would bias the pass rate. 
Pass after Rectification at Station (PRS) results are excluded, so the model predicts a clean pass/fail outcome, meaning borderline cases fixed-on-site are not modelled.
The model uses vehicle age (derived from first use date and test date), mileage, fuel type, make, and engine size as features.
