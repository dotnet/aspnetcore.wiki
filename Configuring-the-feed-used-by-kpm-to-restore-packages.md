Once KRE is installed on the machine, the ‘kpm’ command can be used to manage packages for the project. For example, ‘kpm restore’ command downloads all packages that are listed in the project.json file. ‘kpm’ uses Nuget internally to download packages and hence points to the Nuget feed (https://www.nuget.org/api/v2/) by default. Since the VNext packages are available on the myget feed, we need to update the feed to this so that packages can be looked up on this feed.


Configuring the feed for Nuget is done via a Nuget.config file which is available in the user profile folder. On Windows machine it can be found at **%AppData%\Nuget\Nuget.config** and on &#42;nix machines which run ASP.NET via Mono it can be found at **~/.config/Nuget/Nuget.config**. By default the content should be 

```xml
<?xml version=”1.0” encoding=”utf-8”?>
<configuration/>
```

In addition, the samples on the Home repo and MusicStore as well as Bug Tracker have Nuget.config in their root folders. These have the vnext feed in them and hence ‘kpm restore’ on these applications pulls in the right set of packages.

There are two feeds from where developers can download VNext packages 

* **https://www.myget.org/F/aspnetmaster/api/v2/**
This feed contains the release version of the packages for each milestone, for example, 1.0.0-alpha4. 

* **https://www.myget.org/F/aspnetvnext/api/v2/**
This feed contains the nightly dev packages with build numbers, for example, 1.0.0-beta1-10435. 

## Updating feed on Windows machines
### Windows machine with Visual Studio 2014 Preview
On Windows machine with Visual Studio 2014 Preview installed with Alpha4 bits, this can be done through the Package Manager Console Settings. Open Tools--> Options--> Nuget Package Manager--> Package Sources. Add the above master or vnext feeds and save. This should update the Nuget.config file automatically. 

[[images/nugetPackageSourcesOptions.png]] 

### Window machine without Visual Studio 2014 preview
On Windows machines without VS installed, the nuget feed can be updated in the **%AppData%\Nuget\Nuget.config** folder. 
To pull the packages from the ‘vnext’ feed on Myget update the content of the files to 

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="AspNetVNext" value="https://www.myget.org/F/aspnetvnext/api/v2/" />
    <add key="nuget.org" value="https://www.nuget.org/api/v2/" />
  </packageSources>
  <disabledPackageSources />
  <activePackageSource>
    <add key="nuget.org" value="https://www.nuget.org/api/v2/" />
  </activePackageSource>
</configuration>
```


If you need to pull the packages from the master feed update the ‘AspNetVNext’ feed to ‘https://www.myget.org/F/aspnetmaster/api/v2/’

## Updating feed on *Nix machines
Install Mono on the machines to run VNext projects. Once Mono is install the nuget config file can be found at **~/.config/Nuget/Nuget.config**.
To pull the packages from the ‘vnext’ feed on Myget, open the file in any text editor and update the contents to

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="AspNetVNext" value="https://www.myget.org/F/aspnetvnext/api/v2/" />
    <add key="nuget.org" value="https://www.nuget.org/api/v2/" />
  </packageSources>
  <disabledPackageSources />
  <activePackageSource>
    <add key="nuget.org" value="https://www.nuget.org/api/v2/" />
  </activePackageSource>
</configuration>
```


If you need to pull the packages from the master feed update the ‘AspNetVNext’ feed to ‘https://www.myget.org/F/aspnetmaster/api/v2/’
