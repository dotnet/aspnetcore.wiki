Hello! Thank you for helping out we really appreciate it! The infrastructure around projects can be intimidating; here's what I had to learn to work smoothly:

### Installation
```
git clone https://github.com/aspnet/AspNetCore.git
cd AspNetCore
git submodule update --init --recursive
.\restore.cmd
. .\activate.ps1
```

*(for more detail see [our official guide](https://github.com/aspnet/AspNetCore/blob/master/docs/BuildFromSource.md))*

*(if restore fails complaining about Java JDK not being found, run `eng\scripts\InstallJdk.ps1`)*

### Opening a Project

Don't start VS by itself! Navigate to a solution folder, and run `.\startvs.cmd`. This ensures paths and SDKs and configurations end up in the right places.

### If Unit Tests Won't Run

There's dlls locked by a zombie process. Use Task Manager (or Process Explorer) to find and kill it. Probably named "dotnet.exe".

### If Stuff Is Generally Broken

Close VS, from the repo home re-run:

```
. .\activate.ps1
.\restore.cmd
```


If this doesn't work, first commit anything you want to keep, then

```
git clean -xdf -e .dotnet
.\build.cmd /t:Noop -norestore
. .\activate.ps1
```

### If "Code Check" Has Failed on Your PR

Probably need to regen refs. Navigate to your solution directory and run

```dotnet msbuild /t:GenerateReferenceSource```
