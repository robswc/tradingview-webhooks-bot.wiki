The quickest way to learn TVWB is to create with it!  We can create a simple event and action to demonstrate the basic concepts and usage of TVWB.

### Creating the new Event and Action

- navigate to the root directory `tradingview-webhooks-bot/app/`

- open a terminal window and run `manage.py create event MyNewEvent my_new_event`

- next, run `manage.py create action PrintDetails print_details`

### Editing the Action and registering with the Event

Now that are our event and action have been created, we can edit the files found in `app/events/` and `app/actions/`.

- open `app/events/print_details`

- navigate to the `run()` method.

- insert the following code under `# run logic here`, so that it looks like the below code block.

```python
# run logic here
symbol = data.get('symbol')
price = data.get('price')
print(symbol, 'is at', price)
return {'Status': 'OK'}
```

