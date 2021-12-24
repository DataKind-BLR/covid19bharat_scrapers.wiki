We follow a similar process of how covid19india.org did this. [Read about that here](https://blog.covid19india.org/2020/06/07/shifttonewversion/)

# (Updated) Steps to move to a new sheet

For reference - we'll use the following example. We are currently moving from `v37` to a new file called `v38`

### 1. Duplicate the existing file

In the same google drive folder, create a copy of the previous version of the file

### 2. Rename the file

Rename file using the following convention `2021-12-18_covid19bharat_v37_dec18`
* `YYYY-MM-DD` - This is the date format of the date from which this sheet will be used. This will usually the date right after the last entry point in the `Raw_Data` sheet of the previous file.
* `v37` - Simply increment by 1. Eg: next one would be `v38`
* `dec18` - Is the same date as the beginning of the file written explicitly in this format

### 3. Clear Raw_Data

In the new sheet `v38` - clear all the Raw_Data entry points

### 4. Previous Partition

Open the older version `v37` file and copy the following sheets into the respective destination sheets in `v38`
1. Copy `v37` `Statewise` sheet data -> `v38` `Statewise_Previous_Partition` (NOTE: paste only as values, without formulas)
2. Copy `v37` `Districtwise` sheet data -> `v38` `Districtwise_Previous_Partition` (NOTE: paste only as values, without formulas)

### 5. Share

Provide individual sheet permissions to respective volunteers in the new `v38` file.

### 6. Tech Changes

* Go to the data repository and add the new sheet id's url to be synched with the repository. See [this file](https://github.com/DataKind-BLR/covid19bharat_data/blob/main/src/sheets-to-csv.js)