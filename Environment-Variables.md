Waffle supports some environment variables that allow you to change its behavior in global contexts.

## ```WAFFLE_HOME```

Waffle needs a place to keep track of temporary files. This space may also be used in the future to hold global configuration. By default, Waffle will attempt to create a `.waffle` directory in the user's home directory. If you wish to change this location, you can define `WAFFLE_HOME` and Waffle will use this location instead.
