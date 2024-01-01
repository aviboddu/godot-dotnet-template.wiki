The Input Manager is an autoloaded singleton. It has several static methods:
* `SwapEvent(StringName action, InputEvent remove, InputEvent add)` - This method will swap the given input events for an action. If `remove` is `null`, `add` will simply be added. If `add` is `null`, `remove` will simply be removed. The configuration will change accordingly.
* `GetInputEvents(StringName action)` - This method returns all relevant input events for a given action. If the player is currently using a controller, it will return only controller events, otherwise it will return only keyboard and mouse events.
* `GetCustomActions()` - This method will return only the actions which are not built-in.

The values will automatically be instantiated based on a config file ./config.ini or from default settings.