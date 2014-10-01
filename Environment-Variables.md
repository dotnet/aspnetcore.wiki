The following is a table of environment variables that can be set that will affect various parts of the runtime.

|Key  |Description|
|---- |-----------|
KRE_HOME | A semicolon separated list of paths that Helios can search for the KRE it needs
KRE_TRACE | Set to 1 to see verbose output from the KRE (stack traces and debug information)
KRE_PACKAGES | The root package location, see [Package Locations](Package Locations)
KRE_PACKAGES_CACHE | Location of package cache, see [Package Locations](Package Locations)
KRE_ENV | The environment you are running in, if you have a startup class starting with this name then it will be call the configure method of that class instead of Startup.cs. e.g. DevStartup if KRE_ENV=Dev
                            