The quickest way to learn TVWB is to create with it!  We can create a simple event and action to demonstrate the basic concepts and usage of TVWB.

If you haven't yet set up TVWB, you can find a quick walk through on the main README.md.  Once you have the bot running successfully, you should be ready for the rest of this tutorial!

### Creating the new Event and Action

- navigate to the root directory `tradingview-webhooks-bot/app/`

- open a terminal window and run `manage.py create event MyNewEvent my_new_event`

- next, run `manage.py create action PrintDetails print_details`

### Editing the Action and registering with the Event

Now that are our event and action have been created, we can edit the files found in `app/events/` and `app/actions/`.

- open `app/events/print_details`

- navigate to the `run()` method.

- insert the following code under `# run logic here`, so that it looks like the code block below.

```python
# run logic here
symbol = data.get('symbol')
price = data.get('price')
print(symbol, 'is at', price)
return {'Status': 'OK'}
```

Now, for example, if the alert were coming from AAPL, we would see `APPL is at xxx.xx` printed to the console, whenever the alert is triggered.

### Creating the alert on tradingview

Now that we have the TVWB side set up, its time to go into tradingview.com and set up an alert.

- create a new script, calling it something like `Alert Test`

- paste in the following code:

```javascript
study("Alert Tester")
plot(close)
alertcondition(true)
```

- now navigate to the alerts pane and `Create Alert` (or press Alt+A)

- on the `condition` dropdown, select your script

- for `options` select `once per minute` (this ensures the webhook fires frequently for testing)

- for `alert actions` select `webhook url` and paste in either your server IP or ngrok URL.

- be sure to include `/webhook` at the end of your URL.

- in the `message` paste the following code:

```
{"key": "yourKey", "symbol": "{{exchange}}:{{ticker}}", "price": {{close}}}
```
- replace `yourKey` with the key of `MyNewEvent` which can be found in `my_new_event.py` ([learn more](https://github.com/robswc/tradingview-webhooks-bot/wiki/Webhook-Data#key))

- click `create`

Your webhook alert should fire automatically as soon as you hit create.  Head back to your TVWB console to see if everything is working properly.  You should see some log messages, along with `exchange:symbol is at xxx.xx`.  If so, congrats, that means its working!

### Next steps

- [Using the Interface Tutorial](https://github.com/robswc/tradingview-webhooks-bot/wiki/Simple-Interface-Tutorial)

From here, you can go back and write within the `run` method, anything you want!

I plan to create an "advanced" tutorial to go over how to execute trades with the bot, however, its a bit out of the scope for TVWB.  Any tutorial that show you how to execute a trade within python, can be done with TVWB, as long as its contained within the `run` method!  Here are some I found just while googling around.

- [Using CCXT](https://github.com/ccxt/ccxt/blob/master/examples/py/bitmex-create-order.py) (you'll have to import/install ccxt to python)

- [TDA-api](https://tda-api.readthedocs.io/en/stable/order-builder.html)




