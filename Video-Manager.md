The Video Manager is an autoloaded singleton with 4 properties:
* Resolution
* WindowMode
* RefreshRate
* VSyncMode

All properties, when set, will adjust the appropriate Engine settings and save configs. The values will automatically be instantiated based on a config file `./config.ini` or from default settings.