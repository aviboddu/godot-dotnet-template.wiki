The Logger addon is in `res://addons/logging/` This logger will simply print at different log levels. A minimum log level can be set in Project Settings &rarr; Plugins &rarr; Logger &rarr; Level. The logger has four static methods for different log levels.
* `Logger.WriteError(object message)`
* `Logger.WriteWarning(object message)`
* `Logger.WriteInfo(object message)`
* `Logger.WriteDebug(object message)`

These methods are debug methods (like `Debug.Assert()`), meaning all method calls will be removed in the release build, so ensure there are no side effects within the method calls. For file logging, the Logger uses Godot's inbuilt file logging system, found in the advanced settings in Project Settings &rarr; Debug &rarr; File Logging.