## Data

Webhook data is technically sent to the TVWB as a string, contained within the `message` body of the alert.

However, the data is then converted to json, and then to a python dictionary by TVWB.  In order to make sure this conversion is successful, make sure your webhook data is in proper json format.  An example of proper alert message format would be something like.

```
{"key": "bf432902", "symbol": "{{exchange}}:{{ticker}}", "price": {{close}}, "time": "{{time}}"}
```

The double '{{ }}' represent a tradingview variable.  I.e. `{{exchange}}` will turn into "NASDAQ" if the alert is running on AAPL.

As long as the bot receives proper JSON data, everything will go fine!  **I recommend writing out the data in another editor and then pasting it into the tradingview alert message box, much easier that way!**

## Key

The most important part of the webhook data is the `key`.  This lets TVWB know what event to trigger.  The `key` is a set of random numbers and letters, which adds a bit of security, so that even if someone discovers your bot's URL, they cannot send random webhooks to trigger your events.  You can find the `key` of your event inside the corresponding `.py` file.

```python
class MyEvent(Event):
    def __init__(self, name):
        ...
        self.key = 'bf432902'
```