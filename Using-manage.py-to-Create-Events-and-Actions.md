Manage.py can be used to create Events and Actions to be used by the Tradingview-Webhooksbot.

Commands and Usage are as follows:

# Create
### Usage:

`create [action | event] [Name] [file_name]`

### Description:

Creates an action or event (depending on arguments) to be used by the app.
After the action or event has been created, it can be found in the action/events directory.
The created file is intended to be modified by the user.  More info on how to use event files.

It is recommended to keep the `Name` and `file_name` similar. i.e. SimpleAction and simple_action is good practice.  ACTION_23 and Action23 are not.  This format will keep things cleaner and avoid potential errors :)


### Examples:

`create action NewAction new_action`

> Creates a new action called 'NewAction' with the filename 'new_action'.

`create action MyAction my_action`

> Creates a new action called 'MyAction' with the filename 'my_action'.

`create event MyEvent my_event`

> Creates a new event called 'MyEvent' with the filename 'my_event'.

`create event SpecialEvent special_event`

> Creates a new event called 'SpecialEvent' with the filename 'special_event'.


***

