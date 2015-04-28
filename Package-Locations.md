When restoring packages or resolving dependencies (determining which packages should be loaded) the runtime will look in the package root directory for packages. The package root is determined by the following:

* if `--packages` was passed then it will use that as the packages location
* if `DNX_PACKAGES` was set, then use that as the packages location
* if the application has a global.json and declares a packages location then that will be used
* finally, if none of the above are specified, then we will use the user profile: `%userprofile%\.dnx\packages` or `$HOME/.dnx/packages`

The package root is used to determine which versions of packages can be loaded. At runtime, after the runtime has determined which packages need to be loaded, then it will try to load the packages from the following:

* if `DNX_PACKAGES_CACHE` is defined then it will look there first.
* if there is no cache, or the package is not in the cache, then load it from the package root found above.

### Package Cache ###

The package cache is another location that can contain packages, and the runtime will load packages from the cache in favor of the root package location. However, because the package cache is not taken into account when resolving dependencies the packages need to be in the root package directory. So **a package cache is a directory containing packages that the runtime will load from, but does not participate in dependency resolution.**

The reason for the distinction between a cache and a root package directory is because an application can contain a `*` in its version. If your application depends on 1.0.0-* and you have a 1.0.0-ctp2 deployed with your application, but the global cache has 1.0.0-ctp3, then you most likely want ctp2 to be used. Though it could be loaded from the package cache instead of the root packages folder. Loading packages from the package cache can make a difference in environments like Azure Websites, where the cache can be on the local machine instead of on the network with your application. There can also be advantages from OS level sharing that happens when multiple processes load assemblies from the same location on disk.

A package cache is likely to have all sorts of packages in it, and could be completely out of your control, so we do not want it to influence the runtime too much. **It is purely a loading optimization**.

### Global.json ###

To specify a packages directory in the global.json it would look like this:

```json
{
  "sources": [...],
  "packages": "packages"
}
```
When packing your application with `dnu publish` then the packages your application requires will be put into your output location along with a global.json. The global.json will point at the packages folder relative to your application so that the packed app uses it's packages as the package root. See the [dnu](https://github.com/aspnet/Home/wiki/DNX-Utility) page for details

### Structure on Disk ###

Underneath the directory determined by the logic above we create/expect a directory structure that follows the pattern `location\<package Id>\<package version>\<package contents>`. For example:

```
└───packages
    ├───Microsoft.AspNet.FeatureModel
    │   └───1.0.0-alpha3-10143
    │       │   Microsoft.AspNet.FeatureModel.1.0.0-alpha3-10143.nupkg
    │       │   Microsoft.AspNet.FeatureModel.1.0.0-alpha3-10143.nupkg.sha512
    │       │   Microsoft.AspNet.FeatureModel.nuspec
    │       │
    │       ├───lib
    │       │   ├───K10
    │       │   │       Microsoft.AspNet.FeatureModel.dll
    │       │   │       Microsoft.AspNet.FeatureModel.xml
    │       │   │
    │       │   └───net45
    │       │           Microsoft.AspNet.FeatureModel.dll
    │       │           Microsoft.AspNet.FeatureModel.xml
    │       │
    │       └───_rels
    ├───Microsoft.AspNet.FileSystems
    │   └───1.0.0-alpha3-10122
    │       │   Microsoft.AspNet.FileSystems.1.0.0-alpha3-10122.nupkg
    │       │   Microsoft.AspNet.FileSystems.1.0.0-alpha3-10122.nupkg.sha512
    │       │   Microsoft.AspNet.FileSystems.nuspec
    │       │
    │       ├───lib
    │       │   ├───K10
    │       │   │       Microsoft.AspNet.FileSystems.dll
    │       │   │       Microsoft.AspNet.FileSystems.xml
    │       │   │
    │       │   └───net45
    │       │           Microsoft.AspNet.FileSystems.dll
    │       │           Microsoft.AspNet.FileSystems.xml
    │       │
    │       └───_rels
```