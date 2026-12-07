VersityGW can load shared object plugin files for Backend implementations not included directly in the project.

The invocation for a plugin backend is:
```
versitygw [global options] plugin [--config <config file>] <plugin file>
```

The plugin file is required. `--config` (alias `-c`, environment variable
`VGW_PLUGIN_CONFIG`) passes a configuration path to the plugin. The plugin
determines whether it needs a config file and what format it accepts.

Go plugins must be built with a compatible Go toolchain, dependency
versions, and build settings. See the [Plugin Developer Guide](./Plugin-Developer)
for build instructions and compatibility requirements.