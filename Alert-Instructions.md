# ONLY FOR TVWB 1.0

Alert instructions refer to the instructions (in plaintext) entered into the message input of the Alert Creator within tradingview.  These instructions are then parsed and used by the tradingview-webhooks-bot.  It is important to keep in mind the formatting of the alert instructions, as improperly formatted instructions will not parse.

The main things to keep in mind:
* Only one instruction per line
* Only valid instructions
* Some instructions require integers (or floats/doubles) and some require strings. (no quotes, quotes)

## Sample Alert Instruction Text

```
id: "bot123"
key: "abcd"
symbol: "{{ticker}}"
side: "{{strategy.order.action}}"
qty: {{strategy.order.contracts}}
ord_type: {{plot_3}}
price: -1
limit: {{plot_1}}
stop: {{plot_2}}
```

**Coincides with sample pinescript testing code**

```
//@version=4
strategy("Webhook Tester")

// Limits orders, set to current date.
timecheck = (year == 2020) and (month >= 12) and (dayofmonth > 0)

// Determine long or short.
long = minute % 2 == 0 and timecheck
short = minute % 2 != 0 and timecheck

// Series vars, set for use in alert.
qty = round(25000 / close)
limit_price = long ? close + (close * 0.001) : (short ? close - (close * 0.001) : -1)
limit_price := round(limit_price)
stop_price = long ? close - (close * 0.001) : (short ? close + (close * 0.001) : -1)
stop_price := round(stop_price)

plot(qty)
plot(limit_price)
plot(stop_price)
plot(0)

// If minute is even, do a long order sample.
if (long)
    strategy.entry("Long", strategy.long)
    strategy.exit("Close Long", "Long", limit=limit_price, stop=stop_price)

// If minute is odd, do a short order sample.
if (short)
    strategy.entry("Short", strategy.long)
    strategy.exit("Close Short", "Short", limit=limit_price, stop=stop_price)
```

### Id:
Id is the id of the bot you wish to direct the order to.

**Example:**

`id: "bot123"`

### Key:
Optional.  Needed if bot only accepts instructions with valid key.

**Example:**

`key: "abcd"`

### Symbol:
Symbol to trade.

**Example:**

`symbol: {{ticker}}`

### Side:
Side of trade.  Either buy or sell.  Important to note, side will automatically be set if not provided based off the sign of qty. I.e. if qty is a negative number, side will be set to `sell`, if qty is positive, side will be set to `buy`.

**Example:**

`side: "{{side}}"`

### Qty:
Quantity to trade (in contracts).

**Example:**

`qty: {{qty}}`

### Ord_type:
The type of order.  Currently, can be limit, market or stop.  The number 1 corresponds to `limit`, 0 to `market` and -1 to `stop`.

**Example:**

`ord_type: {{ord_type}}`


### Price:
Optional, the price for limit or stop orders.  The number -1 will be disregarded (if using market).

**Example:**

`price: -1`

### Limit:
Optional.  Used to set the exit order.  Important to note that a limit set to -1 will be regarded as `null`.  This can be useful if you do not want to create an exit order immediately.

**Example:**

`limit: {{}}`

### Symbol:
Optional.  Used to set the stop order.  Important to note that a stop set to -1 will be regarded as `null`.  This can be useful if you do not want to create an exit order immediately.

**Example:**

`stop: {{}}`