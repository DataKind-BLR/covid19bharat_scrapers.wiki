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
3. Copy `v37` `Statewise_Daily` sheet data -> `v38` `Statewise_Daily` (NOTE: paste only as values, without formulas - this should also have all historical data from **14th Mar, 2021** onwards. Ensure only the last row has the formula for future date entries)
4. Copy `v37` `Cases_Time_Series` sheet data -> `v38` `Case_Time_Serices` (NOTE: paste only as values, without formulas - this should also have all historical data from **14th Mar, 2021** onwards. Ensure only the last row has the formula for future date entries)

### 5. Share

Provide individual sheet permissions to respective volunteers in the new `v38` file.

### 6. Publish to Web

In the google sheet go to `File` -> `Share` -> `Publish to Web` & copy the url to the sheet

### 7. Make Tech Changes

Go to the data repository and add the new sheet id's url to be synched with the repository. See [this file](https://github.com/DataKind-BLR/covid19bharat_data/blob/main/src/sheets-to-csv.js). Make the following changes mentioned below in that file

1. Create a new variable `const PUBLISHED_SHEET_ID_37=...` the value is only the id from the url, not the complete url. Eg: if the published url from Step 6 contains something like `https://docs.google.com/spreadsheets/d/e/abracadabra/pubhtml`, then only assign the `abracadabra` part of the url to the variable

2. Synch all the sheets (using sheet ids) for the published url file [over here](https://github.com/DataKind-BLR/covid19bharat_data/blob/49a8ea9d661b87d7e610566a4fb778fe945374b7/src/sheets-to-csv.js#L168). You can sync selected sheets based on it's ids which need to be added to the array of arrays.

3. Synch only the last 2 published urls with the API at the [end of the file](https://github.com/DataKind-BLR/covid19bharat_data/blob/49a8ea9d661b87d7e610566a4fb778fe945374b7/src/sheets-to-csv.js#L276)

### 8. Google Sheets AppScripts

Create the following trigger for triggering `dk_after12Updates_master` function b/w midnight and 1 am daily in AppScripts section of the google sheets