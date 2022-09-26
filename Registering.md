Under the hood, registering is importing and assigning an instance of your Action or Event class to the Action/Event Manager.

Many helper functions help facilitate this.  The best abstraction of this is in the `settings.py` file, located in the `src` directory.  The `tvwb.py` cli tool will more or less modify the `settings.py` file to register, un-register or link actions and events.

In many cases, problems can be solved by manually editing the `settings.py` file, if you have a strong grasp of the underlying concepts.

One thing to keep in mind is that merely creating an action or event does not automatically register it.  **If an action or event is not registered, the app effectively does not recognize that it exists.**

```
python3 tvwb.py action:create NewAction --register
```

Passing the `--register` flag with the create command will automatically register an action or event.

To manually register an action or event (in the case of using community action/events for example) you can use the following command.

```
python3 tvwb.py action:register NewAction
```