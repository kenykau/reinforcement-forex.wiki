TL/DR;

## How to calculate the profit and loss for each trade

A detailed computation please refer to ([fxtrademaker]https://www.fxtrademaker.com/fx_calculation.htm)

Terms we need to define:

### pips: 
The unit of measurement to express the change in value between two currencies is called a “pip.”
* A pip is usually the last decimal place of a price quote.
* Most pairs go out to 4 decimal places, but there are some exceptions like Japanese yen pairs (they go out to two decimal places).
* For example, for EUR/USD, it is 0.0001, and for USD/JPY, it is 0.01.

### points: 
* There are forex brokers that quote currency pairs beyond the standard “4 and 2” decimal places to “5 and 3” decimal places.
* For example, for EUR/USD, it is 0.00001, and for USD/JPY, it is 0.001

The computation formula is given by: 
for buy: (close price - open price) * lots * units per lot - all expenses
for sell: (open price - close price) * lots * units per lot - all expenses 

We can generalize the formula by assigning a positive (+) and negative (-) sign of the buy and sell trades respectively, so the formula will become:
sign * (close price - open price) * lots * units per lot - all expenses (including commission, swap); 
spread is already included in the close and open price no need to considerate any more)

Furthermore, we also need to convert back the profit in quote currency into account currency if they are different. For example, if the trading pair is EURUSD and the account currency is AUD, then we also need the rate of AUDUSD when closing. Otherwise, conversion is no need.

### Spread
We have most of the ingredients of the trading, and spread is not yet discussed. The spread is computed by: ASK price - BID price for each tick. ASK price is the price we used for opening a BUY (LONG) or closing the SELL (SHORT) trade, while the BID price is the price used for opening a SELL (SHORT)  or closing a BUY (LONG) trade. 

This project provides a few ways to compute the spread encapsulated in the SpreadMode class

```python
class SpreadMode(IntEnum):
    BIDASK = 0       #The bid ask field should be included in the csv file
    RANDOM = 1       #Random generated spread, the range can be set in config.py
    IGNORE = 2       #Set spread to be 0
    FIXED = 3        #Set a fixed spread
    SESSIONAL = 4    #Specify the spread according to broker's specification*
```
<sup>*</sup>For some CFD products, spreads are fixed according to the underlying asset e.g.: [pepperstone.com](https://pepperstone.com/en/trading/instruments/index-cfds/)

## Slip page
Whenever you are filled at a price different from the price requested, it’s called slippage. (from [babypipss.com](https://www.babypips.com/forexpedia/slippage))

In this project, slip page mechanism is not yet implement, will add in further update.
