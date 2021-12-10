# Supported Quote Types and Data
The following quote types and data - where it is provided by the quote source - are currently supported:

* **Equities:** price, open, high, low, volume, day change, 52 week high, 52 week low, bid, ask, capitalisation, shares outstanding, PE, dividend yield
* **ETFs:** price, open, high, low, volume, day change, 52 week high, 52 week low, bid, ask, capitalisation, shares outstanding, PE, dividend yield
* **Bonds:** price, open, high, low, volume, day change, 52 week high, 52 week low, bid, ask
* **Indices:** price, open, high, low, volume, day change, 52 week high, 52 week low, bid, ask
* **Mutual funds:** price, day change, 52 week high, 52 week low
* **Currency pairs:** exchange rate

# Portfolio Status Bar Index Values
The Money portfolio status bar index values require the correct symbols to be defined in your Money file, otherwise the index value will be shown as *N/A*. Use the following index symbols within your Money file to enable the portfolio status bar index values to be displayed correctly: `$US:INDU` (DJIA), `$US:INX` (S&P 500), `$US:FTSE` (FTSE 100), `$US:COMPX` (NASDAQ Composite). The translation is done as a part of the auto-complete URL processing - the symbols in your Money file will not themselves be changed.