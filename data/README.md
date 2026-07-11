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
3. Download and extract the ZIP file
4. Locate the January extract, named dft_test_result_extract_202501.csv
5. Move this file into the project’s `data/raw/` directory.

The monthly files are named sequentially using the format YYYYMM; for example, January is 202501, February is 202502, and December is 202512. Only the January extract is used in this project.

## Directory structure

- `raw/`: Original downloaded files, not committed
- `processed/`: Cleaned or transformed files
