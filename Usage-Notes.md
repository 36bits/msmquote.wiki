# Supported Microsoft Money Versions
**msmquote** has been tested with the following versions of Microsoft Money:
* Microsoft Money Plus Sunset (17.0.120.3817)
* Microsoft Money 2005 (14.0)
* Microsoft Money 2004 (12.0)

# Known Issues
* Portfolio update timestamp and status line index values are displayed correctly in Money 2004 but not in Money 2005 or Money Plus Sunset.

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

# Java Runtime Environment
The **msmquote** ZIP archive includes the Java Runtime Environment (JRE) needed to run **msmquote**.  There is no requirement to install an additional JRE.