Tradingview Webhooks Bot comes with special builtin actions.  Below is information on using these builtin actions.

## LogEvent

LogEvent works with the tradingview-webhooks-bot interface.  Adding this action will store the event trigger data into a special log file, for easy viewing of strictly the data of event triggers.  This is different from general log files, which log things like the time the event was initialized, any errors that may occur and other general information.

### Usage

LogEvent is fairly simple, just include the action in the `actions` of any event you want to log.  Then use the tradingview-webhooks-bot interface to load the GUI, then navigate to `Events Log`, located at the top of the screen.

## Alerts

Alerts simply use the native notifications of your operating system to create alerts when the action is run.

### Usage

Include the action in the `actions` of any event you want to receive an alert for.