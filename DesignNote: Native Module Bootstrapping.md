_Note: design notes are point in time snapshots of thinking at any given time. They don't necessarily represent the state of the world at any point._

The principle we are following with the native module is to make it as dumb as possible, so all it really does is find and run a bootstrapper package that you can carry with your application if you wish.
 
Given that the native module is IIS specific we will be using the web.config file to configure it. The assumption here is that most applications will want to specify some form of IIS configuration which will require a web.config.
 
The settings will look like this (_names will probably change_):

```xml
<appSettings>
  <add name="kpm-package-path" value="../appdata/packages" /> <!-- OPTIONAL -->
  <add name="bootstrapper-version" value="1.0.3" />
 
  <add name="kre-package-path" value="../appdata/packages" />  <!-- OPTIONAL -->
  <add name="kre-version" value="1.0.3" />
  <add name="kre-clr" value="CLR|CoreCLR" />
</appSettings>
``` 
 
The native module will look in the global package cache for the version of the bootstrapper that’s specified. If the version asked for is not in the cache then it will look in the path given, then fail if it still cannot find it.
 
Once the bootstrapper is located we will call its main entry point, and the bootstrapper will then then use the KRE settings to find the KRE and boot the app. The bootstrapper will look in the global package cache before using the kre-package-path key as well.
 
When using Helios to boot a desktop application we are leveraging a bunch of code inside system.web/web engine 4 that can do things like setup health monitoring, IIS suspension, and some other things.  We have been talking about having the native module support desktop as well as Core CLR, but when running on Desktop you will not get any of the extra features that system.web/web engine 4  gives you. If we do this then the native module with full CLR gives you a middle ground that's less compatible with older code but closer to running on Core CLR.