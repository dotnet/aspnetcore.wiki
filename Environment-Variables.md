The following is a table of environment variables that can be set that will affect various parts of the runtime.

|Key  |Description|
|---- |-----------|
DNX_HOME | A semicolon separated list of paths that Helios can search for the DNX it needs
DNX_TRACE | Set to 1 to see verbose output from the DNX (stack traces and debug information)
DNX_PACKAGES | The root package location, see [Package Locations](Package Locations)
DNX_PACKAGES_CACHE | Location of package cache, see [Package Locations](Package Locations)
ASPNET_ENV | The environment you are running in, if you have a startup class ending with this name then it will be call the configure method of that class instead of Startup.cs. e.g. StartupDev if ASPNET_ENV=Dev
DNX_APPBASE | 
DNX_NO_BREADCRUMBS | See servicing. Disabling breadcrumb writing exists for isolating perf regressions.
DNX_SERVICING |
DNX_COMPILATION_SERVER_PORT | 
DNX_GLOBAL_PATH |
DNX_FRAMEWORK |
DNX_CONFIGURATION |
DNX_CONSOLE_HOST |

                            