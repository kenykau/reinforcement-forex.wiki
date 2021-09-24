TL/DR;

## Trading stocks, funds and ETF are bit different from leverage trading

1. The entry level for leverage trading is much lower than trading stocks in terms of initial capital.
1. Short selling is relatively easy in leverage trading compare to other vehicles.
1. Nearly around the clock trading in leverage trading seems to be more trading opportunities.
1. Most liquidity market in the world, means less human manipulation.

## Some features in leverage trading

1. leverage trading is more risky than other as the risk also enlarged
1. real-time/historical data are freely accessible using MT4/MT5
1. A lot of technical analysis tools available in the market. (MT4/MT5/TradingView/talib)
1. Leverage trading, especially Forex, CFD are decentralized. The volume indicated is only valid for the broker but not the underlying instrument.

## Terminologies

1. Account Currency: The currency of the trading account, or the currency you deposit into your trading account
1. Trading Symbol/Instrument: The underlying trading asset. 
   1) For forex type instruments, it will look like: EURAUD, USDJPY or CHFJPY etc.
   1) For index type CFD instruments, it will look like: HK50, GER30 or JPN255 etc.
   1) For commodity/energy instruments, it will look like: UKOIL, XNGUSD or WHEAT etc.
   1) There are other types of instruments, you should look at the specifications provided by the broker
1. BASE CURRENCY and QUOTE CURRENCY: The BASE CURRENCY acts as the stock name you trade in the stock market, while the QUOTE CURRENCY acts as your account currency in your stock trading account.
   1) It is easier to under stand that in stock market, i.e.: AAPL @USD146.83 per share. We pay USD146.83 to buy 1 SHARE of APPLE stock. (AAPL à BASE, USD à QUOTE)
   1) In forex market, the trading instrument symbol exist in pairs like EURAUD, the left-hand side indicating the BASE CURRENCY, while the right-hand side indicating the QUOTE CURRENCY. EURAUD @1.61488 è EUR1.00 = AUD1.61488. We BUY 1 EUR using 1.61488 AUD.
   1) For Index type CFD instrument, i.e.: HK50, the BASE is HK50 index, the QUOTE currency is HKD; GER30, the BASE GER30 index, the QUOTE currency is EUR. That information can get from broker’s trading specification
   1) For other type instrument, always check the specification.
1. Lots: The standard units in open the position. For forex, 1 Lot means 100,000 units of the BASE currency. Some broker allows fractional lots like 0.1 or 0.01 lots for traders to open the position depending the account type.
1. Leverage trading: also know as margin trading, using a specific ratio of margin to open the position. Usually, the leverage ratio varies from 20:1 to 100:1.
   1) Margin Hold (Margin Required): The amount held to open the position. Margin is calculated by the ratio of leverage, i.e.: the broker provides 100:1 leverage to the retail traders. 
      1. e.g.: if ERUAUD @1.61488, opening 1 LOT LONG (BUY) will be:
         Margin = ASK PRICE \* 1 LOTS / LEVERAGE è 1.61488 \*100,000 / 100 = AUD1614.88
         The margin also need to convert to ACCOUNT currency if the account currency is differed from AUD.
      1. If account currency is USD, we need the rate of AUDUSD at the position opening time: AUDUSD @0.72672
         Margin = Margin Required \* AUDUSD rate = AUD1614.88 \* 0.72672 = USD1,173.57 (if Margin Currency = Base Currency) 
   1) Margin Free: ACCOUNT EQUITY – (MARGIN HOLD IN ACCOUNT CURRENCY).
   1) If Margin Required > Margin Free, the execution of opening position will be failed.

Examples:
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="189" valign="top">
                <p>
                    Account CCY:
                </p>
            </td>
            <td width="76" valign="top">
                <p>
                    USD
                </p>
            </td>
            <td width="47" valign="top">
            </td>
            <td width="104" valign="top">
                <p>
                    Leverage:
                </p>
            </td>
            <td width="66" valign="top">
                <p>
                    100:1
                </p>
            </td>
            <td width="38" valign="top">
            </td>
            <td width="113" valign="top">
            </td>
            <td width="47" valign="top">
            </td>
        </tr>
        <tr>
            <td width="189" valign="top">
                <p>
                    Trading Instrument:
                </p>
            </td>
            <td width="76" valign="top">
                <p>
                    CADCHF
                </p>
            </td>
            <td width="47" valign="top">
            </td>
            <td width="104" valign="top">
                <p>
                    BASE CCY:
                </p>
            </td>
            <td width="66" valign="top">
                <p>
                    CAD
                </p>
            </td>
            <td width="38" valign="top">
            </td>
            <td width="160" valign="top">
                <p>
                    QUOTE CCY:
                </p>
            </td>
            <td width="47" valign="top">
                <p>
                    CHF
                </p>
            </td>
        </tr>
        <tr>
            <td width="260" valign="top">
                <p>
                    Quote CCY - A/C CCY PAIR:
                </p>
            </td>
            <td width="76" valign="top">
                <p>
                    USDCHF<sup>1</sup>
                </p>
            </td>
            <td width="47" valign="top">
            </td>
            <td width="104" valign="top">
                <p>
                    BASE CCY:
                </p>
            </td>
            <td width="66" valign="top">
                <p>
                    USD
                </p>
            </td>
            <td width="38" valign="top">
            </td>
            <td width="113" valign="top">
                <p>
                    QUOTE CCY:
                </p>
            </td>
            <td width="47" valign="top">
                <p>
                    CHF
                </p>
            </td>
        </tr>
        <tr>
            <td width="189" valign="top">
                <p>
                    RATES:
                </p>
            </td>
            <td width="76" valign="top">
                <p>
                    CADCHF
                </p>
            </td>
            <td width="151" colspan="2" valign="top">
                <p>
                    @0.72785
                </p>
            </td>
            <td width="104" colspan="2" valign="top">
                <p>
                    USDCHF
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    @0.92995
                </p>
            </td>
            <td width="47" valign="top">
            </td>
        </tr>
        <tr>
            <td width="189" valign="top">
                <p>
                    Margin Hold:
                </p>
            </td>
            <td width="491" colspan="7" valign="top">
                <p>
                    CAD100,000 = 0.72785*100,000/100 = CHF727.85
                </p>
                <p>
                    CHF727.85 / USDCHF@ 0.92995 = USD782.68
                </p>
            </td>
        </tr>
        <tr>
            <td width="680" colspan="8" valign="top">
                <p>
                    Note:
                </p>
                <p>
                    1. The Account Currency is the BASE Currency side
                </p>
            </td>
        </tr>
    </tbody>
</table>

<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="189" valign="top">
                <p>
                    Account CCY:
                </p>
            </td>
            <td width="76" valign="top">
                <p>
                    USD
                </p>
            </td>
            <td width="47" valign="top">
            </td>
            <td width="104" valign="top">
                <p>
                    Leverage:
                </p>
            </td>
            <td width="66" valign="top">
                <p>
                    100:1
                </p>
            </td>
            <td width="38" valign="top">
            </td>
            <td width="113" valign="top">
            </td>
            <td width="47" valign="top">
            </td>
        </tr>
        <tr>
            <td width="189" valign="top">
                <p>
                    Trading Instrument:
                </p>
            </td>
            <td width="76" valign="top">
                <p>
                    EURAUD
                </p>
            </td>
            <td width="47" valign="top">
            </td>
            <td width="104" valign="top">
                <p>
                    BASE CCY:
                </p>
            </td>
            <td width="66" valign="top">
                <p>
                    EUR
                </p>
            </td>
            <td width="38" valign="top">
            </td>
            <td width="113" valign="top">
                <p>
                    QUOTE CCY:
                </p>
            </td>
            <td width="47" valign="top">
                <p>
                    AUD
                </p>
            </td>
        </tr>
        <tr>
            <td width="260" valign="top">
                <p>
                    Quote CCY - A/C CCY PAIR:
                </p>
            </td>
            <td width="76" valign="top">
                <p>
                    AUDUSD<sup>2</sup>
                </p>
            </td>
            <td width="47" valign="top">
            </td>
            <td width="104" valign="top">
                <p>
                    BASE CCY:
                </p>
            </td>
            <td width="66" valign="top">
                <p>
                    AUD
                </p>
            </td>
            <td width="38" valign="top">
            </td>
            <td width="160" valign="top">
                <p>
                    QUOTE CCY:
                </p>
            </td>
            <td width="47" valign="top">
                <p>
                    USD
                </p>
            </td>
        </tr>
        <tr>
            <td width="189" valign="top">
                <p>
                    RATES:
                </p>
            </td>
            <td width="76" valign="top">
                <p>
                    EURAUD
                </p>
            </td>
            <td width="151" colspan="2" valign="top">
                <p>
                    @0.72785
                </p>
            </td>
            <td width="104" colspan="2" valign="top">
                <p>
                    AUDUSD
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    @0.72672
                </p>
            </td>
            <td width="47" valign="top">
            </td>
        </tr>
        <tr>
            <td width="189" valign="top">
                <p>
                    Margin Hold:
                </p>
            </td>
            <td width="491" colspan="7" valign="top">
                <p>
                    EUR100,000 = 1.61488*100,000/100 = AUD1,614.88
                </p>
                <p>
                    AUD1,614.88 * AUDUSD @0.72672 = USD1,173.57
                </p>
            </td>
        </tr>
        <tr>
            <td width="680" colspan="8" valign="top">
                <p>
                    Note:
                </p>
                <p>
                    1. The Account Currency is the Quote Currency side
                </p>
            </td>
        </tr>
    </tbody>
</table>

## SWAP

A swap is interest paid or received for holding a position over rollover/end of day. [global prime](https://www.globalprime.com/trading-conditions/swaps-financing/)

Note points:
The swap rates are different for long or short position of each symbol (instrument). 
The SIGN of the swap rates. -ve sign means the amount will be deducted from your account, while the +ve sign means amount will be received. (As a convention in this project, I use the +ve sign for deduction and -ve sign for receiving swap)
Swap date: usually on Wednesday, the broker will charge you 3 times, as 1 for Wednesday, and 2 for Saturday and Sunday.
