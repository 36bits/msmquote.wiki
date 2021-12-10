# Yahoo Finance API with Auto-Completed URL
Use the following source parameter to update quote data using a list of security and currency exchange rate symbols generated automatically from your Money file: 

`https://query2.finance.yahoo.com/v7/finance/quote?symbols=`

## Usage Notes
### Display a List of the Automatically Generated Symbols
To display a list of the symbols generated from your Money file **without** updating any quote data, simply append a `?` to the source parameter as follows:

`https://query2.finance.yahoo.com/v7/finance/quote?symbols=?`

### Symbol Translation
Where symbols are found in your Money file that are not in the Yahoo Finance format, **msmquote** will attempt to translate them into their Yahoo Finance equivalents based on the symbol and its associated country.
  
For example:
  
- `TSCO` with *Country/Region* set to *Great Britain* will be translated to `TSCO.L`
- `FR:CA` with *Country/Region* set to *France* will be translated to `CA.PA` 
- `CA` with *Country/Region* set to *France* will be translated to `CA.PA`
- `US:WMT` with *Country/Region* set to *United States* will be translated to `WMT`
- `WMT` with *Country/Region* set to *United States* will be unchanged and remain `WMT`
 
The translation is carried out as a part of the auto-complete URL processing - the symbols in your Money file will not themselves be changed.

### Selecting which Securities to Update
When using an auto-completed URL you may wish to limit which securities are updated. This can be acheived as follows:

* **Money Plus:** from the *Portfolio Manager* go to *Update prices->Pick quotes to download*. From there check those securities for which you wish to update quote data.

* **Money 2005:** from the *Portfolio Manager* go to *Update prices->Pick online prices to download*. From there check those securities for which you wish to update quote data.

* **Money 2004:** from the *Investing* drop-down menu go to *Portfolio->Update prices->Pick prices to download*. From there select those securities for which you wish to update quote data.
  
### Selecting which Exchange Rates to Update
When using an auto-completed URL you may wish to limit which currencies are updated. This can be acheived as follows:

* **Money 2005, Money Plus:** from the *Tools* drop-down menu go to *Settings->Program Settings->Update Currencies*. From there check or uncheck *Update exchange rate online* as desired.


* **Money 2004:** from the *Tools* drop-down menu go to *Options->Currencies*. From there check or uncheck *Update exchange rate online* as desired.

# Yahoo Finance API with User-Completed URL
You can define your own list of security and currency exchange rate symbols to update after the `symbols=` statement in the source parameter.

For example, the following source parameter will update quota data for Walmart Inc., Tesco PLC, Carrefour SA, the FTSE-100 index and the Pound Sterling/Euro exchange rate:

`https://query2.finance.yahoo.com/v7/finance/quote?symbols=WMT,TSCO.L,CA.PA,^FTSE,GBPEUR=X`

Replace the symbols after the `symbols=` statement with those for the securities and currency exchange rates in your Money file that you wish to update. It should be possible to include any symbol for which quote data is available on [Yahoo Finance](https://finance.yahoo.com/). The symbols must match those defined in your Money file.

## Usage Notes
### Yahoo Finance Currency Exchange Rate Symbols
The Yahoo Finance API understands currency exchange rate symbols in the format `FOOBAR=X`, where `FOO` and `BAR` are the ISO codes of the currencies for which you wish to update the exchange rate. `FOO` should typically be set to the ISO code of the base currency in your Microsoft Money currency table.
  
For example, if your base currency is the Euro then you would use the symbol `EURCHF=X` to obtain the exchange rate for Swiss Francs to the Euro.  

# Google Sheets Spreadsheet
Use the following source parameters to update your Money file with quote data from a Google Sheets spreadsheet containing values provided by the [GOOGLEFINANCE](https://support.google.com/docs/answer/3093281) security information function:

`spreadsheetID range`

For example, the following source parameters will update quote data using the [msmquote sample](https://docs.google.com/spreadsheets/d/12-BAujeX03eIVczuRtdqcMI2K8FokGiFvYc3x6IbiYA/edit?usp=sharing) Google Sheets spreadsheet as the source:

`12-BAujeX03eIVczuRtdqcMI2K8FokGiFvYc3x6IbiYA sample!A1:P16`

You should copy the sample spreadsheet to your own Google Drive and modify as required. You must retain the column header names as in the sample spreadsheet but rows can be changed, added or deleted as necessary.

## Usage Notes
### Spreadsheet ID
The `spreadsheetID` parameter can be found within the Google Sheets URL of the source spreadsheet as follows:

`https://docs.google.com/spreadsheets/d/spreadsheetID/edit#gid=0`

### Using a Google Sheets Spreadsheet Quote Source for the First Time
When you run **msmquote** for the first time with a Google Sheets spreadsheet as a quote source you will be prompted to authorise access to your Google Sheets spreadsheets. A browser window will open automatically and you will be prompted as follows:

1. Choose the Google account that you wish **msmquote** to be authorised to access
2. As **msmquote** is currently unverified by Google you will receive this message:
   > Google hasn't verified this app

   From this page click *Advanced* and then *Go to msmquote (unsafe)*
3. Finally you will receive the message
   > msmquote wants access to your Google Account

   From this page click *continue*

# Historical Data from the Yahoo Finance API
Update historical quote data for a single security with data retrieved from the Yahoo Finance API. For example, the following source parameter will update one month's worth of quote data for Tesco PLC (symbol `TSCO.L`): 
   
`https://query2.finance.yahoo.com/v7/finance/chart/TSCO.L?range=1mo&interval=1d&indicators=quote&includeTimestamps=true`
   
## Usage Notes
### Quote Date Range
The `range=` parameter in the URL for the historical data API controls the date range of the quote data to be retrieved for the given symbol. It takes one of the following arguments: `1d`, `5d`, `1mo`, `3mo`, `6mo`, `1y`, `2y`, `5y`, `10y`, `ytd`, or `max`.

# Historical Data from a Yahoo Finance CSV File
Update historical quote data for a single security using a CSV file generated by the Yahoo Finance historical prices download facility. The CSV filename must be in the format `symbol_currency_quotetype.csv`, where:   
- `symbol` matches the symbol in your Money file that you wish to update
- `currency` is the three-character Yahoo Finance currency code of the quote data, for example 'GBp'
- `quotetype` is the quote type, currently one of `EQUITY`, `BOND`, `INDEX` or `MUTUALFUND`.       

For example, the following source parameter will update quote data for Tesco PLC (symbol `TSCO.L`) from a CSV file containing quote values in British pence:   
   
`TSCO.L_GBp_EQUITY.csv`