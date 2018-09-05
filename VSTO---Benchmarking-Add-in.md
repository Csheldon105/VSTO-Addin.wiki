Welcome to the VSTO-Addin wiki!

Idea is to create a validation app for Benchmarking which is needed to validate supplier data. The Application checks the data for these requirements and has a reference column at the end of the sheet for validation error. i.e Validation column for these checks

Tests for each data field:

* Trust Annual Spend: Negative Values / No data
* Trust UOP Price: Negative Values / No data
* Trust Usage: Negative Values / Non Integer Usage / No data 
* Trust UOM: Negative Values / Non Integer / No data

**Idea** - Create Calculated Spend Column for Variance Check - provide string for validation error i.e High Variance 
Calculated Columns to be inserted to provide Variance check 
Insert Column (Trust Calculated Spend) =  UOP Price * Trust Usage
Insert Column (Variance) = Trust Calculated Spend - Trust Annual Spend
If (Variance > 20)
insert variance error "High Variance, Investigate"  

Problem: Validation error may be more than 1 at a time? Add validation string errors together and place into "Validation" Column
Solution: 