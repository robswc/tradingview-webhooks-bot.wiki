# The Core Concepts

The bread and butter of TVWB is the event-action system.  This guide will explain how events and actions work and how they can be utilized.

## Events

Events are simply events.  The **main** event with TVWB will be webhooks.  However, events could also be intervals, manual triggers, emails, etc.  When an event is triggered, it will run actions that have been registered to said event.  For example, when you receive a signal that there is a terrible storm coming (the event), your actions are to take shelter, grab a radio, etc.  When the bot receives a webhook, it will check which events should be triggered, what actions are registered to the event and promptly execute those actions. [Events can be created with manage.py](https://github.com/robswc/tradingview-webhooks-bot/wiki/Using-manage.py-to-Create-Events-and-Actions) and are contained within their own `.py` files inside the `components/events/` directory.

## Actions

Actions are actions.  Better put, actions are `.py` files containing things you want to happen when an event is triggered.  [Actions are also created using manage.py](https://github.com/robswc/tradingview-webhooks-bot/wiki/Using-manage.py-to-Create-Events-and-Actions)

## Notes

Always use manage.py to create new Events/Actions unless you know what you're doing!

## Tutorials

- Simple Webhook Event