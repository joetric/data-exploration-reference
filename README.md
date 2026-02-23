# Data exploration one-page reference

## External references
https://machinelearningmastery.com/data-preparation-techniques-for-machine-learning/ 
https://www.kdnuggets.com/2021/10/four-basic-steps-data-preparation.html

## Data exploration issues
adapted from Dusan Ramljak slides, 9 Nov 2023

### File

Clean, ingest or ingest, clean? Clean and overwrite, or preserve raw file? Save cleaned data, or pipe to data frame? Backup? Plan for file corruption. Ref: [Data Science at the Command Line (oreilly.com)](https://learning.oreilly.com/videos/data-science-at/9781491915165/)

### Know your data

How many points? What are the data types? Continuous, categorical, etc.? Labels? Balance?

### Remove / reformat values:

PII, unneeded stuff taking up memory, remove formatting – spaces, punctuation ($, %, etc.) etc.

Correct / stem / lemmatize / lowercase values – what are the exceptions? (Bill v. bill)

Spelling errors? Obviously wrong numerical values with known correct value?

Numeric data stored as text?

Harmonize Boolean data: 0/1, Yes/No, True/False, to single format

Binning, one-hot encoding

Remove duplicates.

**After any transformation, provide stats & plots**

### NULL or missing values, -1, 99999

Drop, replace, impute?

Numeric: central tendency measure

Categorical: most frequent

Binary: most frequent or make a third ‘unknown’ category

Plot to check for missing values

### Outliers (stats, plots)

Plot to check for outliers (linear regression is esp. sensitive)  
Is ‘outlier’ an indicator for missing value (ex. 99999)? Lather. Rinse. Repeat.

### Data distributions

How many points? Do duplicates skew the perceived distribution? May need to de-duplicate multiple times. Is it balanced? Does it meet model assumptions (linear regression etc.)?

### Plot relationships among variables  

