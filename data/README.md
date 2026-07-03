# Data

This directory contains the data used in this project.

Raw data files are not committed to version control because the MOT extracts are publicly available and may be large. 
Instead, this README explains how to download the data and where to place it.

## Source

Publisher: Driver and Vehicle Standards Agency  
Dataset: MOT testing data results extracts (2025)  
Source: https://open.data.dvsa.gov.uk/mot-anonymised/index.html  
Licence: Contains information licensed under the Open Government Licence v3.0. 

## Download Instructions

1. Visit https://open.data.dvsa.gov.uk/mot-anonymised/index.html  
2. Select the dataset named: `MOT testing data results extracts (2025)`
3. Download the ZIP file
4. Unzip the file, and save the CSVs to `data/raw/`

## Directory structure

- `raw/`: Original downloaded files, not committed
- `processed/`: Cleaned or transformed files
