# Supported Microsoft Money Versions
**msmquote** has been tested with the following versions of Microsoft Money:
* Microsoft Money Plus Sunset (17.0.120.3817)
* Microsoft Money 2005 (14.0)
* Microsoft Money 2004 (12.0)

# Exit Codes
**msmquote** returns the following exit codes:
* `0` Execution completed successfully
* `1` Execution completed with warnings
* `2` Execution completed with errors

# Supported Quote Types and Data
The following quote types and data - where it is provided by the quote source - are currently supported:

* **Equities:** price, open, high, low, volume, day change, 52 week high, 52 week low, bid, ask, capitalisation, shares outstanding, PE, dividend yield
* **ETFs:** price, open, high, low, volume, day change, 52 week high, 52 week low, bid, ask, capitalisation, shares outstanding, PE, dividend yield
* **Bonds:** price, open, high, low, volume, day change, 52 week high, 52 week low, bid, ask
* **Indices:** price, open, high, low, volume, day change, 52 week high, 52 week low, bid, ask
* **Mutual funds:** price, day change, 52 week high, 52 week low
* **Currency pairs:** exchange rate

# Portfolio Status Bar Index Values
The Money portfolio status bar index values will be shown as *N/A* unless the correct symbols are defined in your Money file. Use the following symbols within your Money file to enable the portfolio status bar index values to be displayed correctly:

* DJIA `$US:INDU`
* S&P 500 `$US:INX`
* FTSE 100 `$US:FTSE`
* NASDAQ Composite `$US:COMPX`

# Investment Country/Region
The **msmquote** Yahoo Finance auto-completed URL processing currently translates the following Money investment country/region values to these Yahoo Finance exchange suffixes:

* Belgium -> `.BR`
* Brazil -> `.SA`
* Canada -> `.TO`
* France -> `.PA`
* Germany -> `.F`
* Great Britain -> `.L`
* South Africa -> `.JO`
* Switzerland -> `.SW`
* United States -> this is a special case and is translated to an empty suffix

If the country/region for an investment is not yet translated by **msmquote** then you will need to enter the Yahoo Finance symbol yourself into the Money investment symbol field. If the symbol field begins with a Money exchange prefix in the format `XX:` then you will also need to carry out the steps needed to remove the prefix (instructions provided [here](https://github.com/36bits/msmquote/wiki/How-To#remove-the-money-exchange-prefix-from-an-investment-symbol)) in order to enter the Yahoo Finance symbol.

Please feel free to request the addition of a country/region value translation through one of the **msmquote** [support channels](https://github.com/36bits/msmquote/wiki/How-To#get-support).

# Java Runtime Environment
The **msmquote** ZIP archive includes the Java Runtime Environment (JRE) needed to run **msmquote**.  There is no requirement to install an additional JRE.

# Known Issues
* Portfolio update timestamp and status line index values are displayed correctly in Money 2004 but not in Money 2005 and later versions.