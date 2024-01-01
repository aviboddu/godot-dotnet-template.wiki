The Miscellaneous class is a collection of static and extension methods for commonly used functionality.
* `Node.IsValid()` returns whether a node is valid (is not null and is not queued for deletion)
* `Node.CheckedConnect(StringName signal, Callable callable, uint flags = 0)` will connect the node's `signal` to the given callable only if it is not already connected.
* `SceneTree.Crash(ExitCodes codes)` will crash the game with the given exit code.
* `SceneTree.Exit()` will exit the game with an exit code of 0.
* `FastNow()` will quickly return the current DateTime, without accounting for changing time zone during a gameplay session (eg Daylight Savings)