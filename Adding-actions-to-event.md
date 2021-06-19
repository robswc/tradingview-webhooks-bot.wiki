Actions can be added to events like so:


```python
class MyEvent(Event):
    def __init__(self, name):
        super().__init__(name)
        self.name = name
        # add actions
        self.actions = [am.get_action('SimpleAction')] # <- added to actions list via action manager (am)
        self.key = 'bf432902'
```

In this example, the action `SimpleAction` was added to `MyEvent` by including it in the `self.actions` list.  Using the action manager (am) to select an action via name.