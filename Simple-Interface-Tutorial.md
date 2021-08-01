If TVWB is running properly, using the interface is an easy process!

- make sure there is no instance of TVWB running

- run `gui.py`

This will run both `server.py` and `interface.py`.  Navigating to your `URL:PORT` (in most cases 127.0.0.1:5000) you should be presented with a landing page.  Click the `interface` button (bottom of page, blue) and then click `event dashboard`.  This allows you to see all your events and their linked actions.

The biggest benefit to using the interface is the `Data Table`.  The `Data Table` allows you to see a more formalized log of your events.  If `confirm=True` for your event, it will also allow you to confirm or reject event triggers within the `Data Table`.

If you have not done so yet, follow the [Simple Webhook Event](https://github.com/robswc/tradingview-webhooks-bot/wiki/Simple-Webhook-Event-Tutorial) tutorial to get started with a simple event and action.

You should see `MyNewEvent` in your Events Dashboard.  We're going to add confirmation to the event, so that in order for the event to run, we must confirm it using `Data Table`.

- open `my_new_event.py` 

- edit the confirmation attribute, making it true. i.e. `self.confirmation = True`

- reload the server/gui. (Ctrl+C in the console window, then just run `gui.py` again)

- trigger the event with a webhook alert

When the alert comes in, it should now show as needing to be confirmed in the `Data Table`.

You can hit either confirm or reject and it should change to `Processed`.  You should be able to see within your console window that the alert was either confirmed or rejected.  That's all there is to it!

You may want to set some alerts to be confirmed by humans if you're doing initial testing or you just want some eyes on something before taking action.
