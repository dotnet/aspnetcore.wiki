From the ASP.NET intern, here's what I had to learn to work smoothly on the project

### Installation
```
git clone https://github.com/aspnet/AspNetCore.git
cd AspNetCore
git submodule update --init --recursive
.\restore.cmd
. .\activate.ps1
```

navigate to the subfolder you want, then `. .\startvs.cmd` to launch vs


### If Unit Tests Won't Run

There's dlls locked up by a zombie process. Use Task Manager (or Process Explorer) to find and kill it. Probably named "dotnet.exe".

### If Stuff Is Generally Broken

Close VS, from the directory home re-run:

`. .\activate.ps1`

`.\restore.cmd`


If this doesn't work, first commit anything you want to keep, then

`git clean -xdf -e .dotnet`  <-- purge with fire

`.\build.cmd /t:Noop -norestore`

`. .\activate.ps1`

As always, reinstalling the repo is a last resort.

### If Code Check has Failed on your PR

Probably need to regen refs. Navigate to your solution directory and run

```dotnet msbuild /t:GenerateReferenceSource```
