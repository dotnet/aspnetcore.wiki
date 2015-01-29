# global.json SDK Version
This is the version of the KRE that VS will use when opening a solution. When use the version of the kre from the default alias

``` json
{
    "sdk": {
        "version": "1.0.0-beta2",
        "runtime": "coreclr",
        "architecture": "x64"
    }
}
```
- version can be a version or alias
- runtime optionally specifies coreclr, clr, mono
- architecture optionally specifies x32/x64

We considered having this setting in the project.json but decided against it. If we did this then it would be possible to have different versions of the sdk in each project, which would significantly complicate VS logic if it even made sense at all.

If the entry is missing from the global.json then we assume the following:

```json
{
    "sdk": {
        "version": "default"
    }
}
```

__Note__: VS will always give you default.txt with the version of the KRE that comes with the Web Tools Extension.

# Min SDK Version

Minimum version of the SDK that this project should run with. The intent here would be to warn if the version of the runtime that is running the app is lower than the version specified.

__Open items__:
- Should it throw and have a switch to override instead of warning? Risk is that warnings are ignored
- Would tooling put this into the project.json all the time?
- Does it go in the NuSpec for packages and get verified when installing packages?

# Lock File

After restore we would write out a project.lock.json that the runtime takes advantage off to shortcut finding packages. It would contain the entire closure of packages, flattened. It is the super set of dependencies, all dependencies all frameworks.

```json
{
	"locked": "false",
	"packages":[
		{"name":"<name>"},
		{"name":"<version>"}
	]
}
```

If locked is false, then when you run kpm restore it will ignore this file and create a new one. If locked is true then kpm will just restore the named packages instead of doing the graph walk and dependency resolution algorithm.

At runtime we assume that the lockfile is correct, and so the runtime can only use versions of packages that appear in this file. When writing out this file it doesn't do cousin resolution, so multiple versions of the same package can appear in the list but we will only use one of them at runtime. This file represents the world as far as the runtime is concerned there are no other packages in existence. 
 
If you add a dependency to project.json and the file is locked then restore should fail. To do this we would need to detect that the project.json is different.

Restore will always generate a lock file.

Feature of VS is to not run restore if dependencies are resolved, if you run a different app to populate the cache and then open this one it's difficult to determine if restore should run or not. The case when there might be a better match.

__Open Items__:
- Does the runtime require a lock file to run? If restore generates it then it should be there all the time.
- Should we have a paired down dev-mode version with less information?
- How should tooling handle locked state?


# FileSystem Name Change

FileSystem package contains the IFileSystem interface, EmbeddedFileSystem, PhysicalFileSystem, and PhysicalFileSystemWatcher.

These are not general purpose file systems, the are:

1. Rooted to a given path
2. Read only
3. Provide fetch by name functionality
4. Enumerate file infos
5. Watch for changes

The abstraction is general enough that it could be implemented by other things that are not traditionally thought of as a file system, such as BlobStorage.

Some of the names we threw out in the meeting:

- FileStash
- FileStorageView
- FileProvider *
- GenericReadOnlyRootedFileProvider
- FileSource
- ReadOnlyFileSystem
- ContentSource
- ContentFileSystem
- ResourceFileSystem
- AssetFileSystem

We decided to go with FileProvider, so that types and namespspaces would look like this:

- Microsoft.AspNet.FileProviders

- Microsoft.AspNet.FileProviders.IFileProvider
- Microsoft.AspNet.FileProviders.PhysicalFileProvider
- Microsoft.AspNet.FileProviders.EmbeddedFileProvider
- Microsoft.AspNet.FileProviders.CombinedFileProvider (union file system)

# Runtime install locations

Eventually KVM will not do global install as a first class command. Instead our MSI will drop the KRE in a global location, something like this: 

* C:\Program Files\Microsoft ASP.NET\runtimes
* C:\Program Files\Microsoft ASP.NET SDK\runtimes

It would also add the program files install location to KRE_HOME.

`KRE_HOME=%USERPROFILE%\.kre;C:\Program Files\Microsoft ASP.NET\`

kpm pack will look in KRE_HOME, if KRE_HOME is not set then we assume the above value is where we should search.

We will expand environment variables.

# KPM install -g:

Restore a package containing a command to a location on disk and allow a user to run them. The experience for consumers of this is that they would run something like `kpm install SpaGenerator -g`. This would download the SpaGenerator package, take the batch files generated for the commands in its project.json, and put them in a location that is on your path. So that you could do something like:

* `kpm install SpaGenerator -g`
* `SpaGen` The SpaGen command would come with the SpaGenerator package and be on your path.

## Packing the application:

Create a NuGet package that depends on other NuGet packages as normal. `Install -g` will download the package, and write out a batch file to execute the packages assembly. 

project.json and lock file will be in nupkgs, it will be there anyway for other reasons.

## Specifying runtime version

We would allow setting the KRE version/relative path to KRE when installing. 

e.g. `kpm install <name> -g --runtime <version>`.

This would install this command and have it use the specified version of the KRE, regardless of what's the current KRE in use.

## Exporting commands
We would have metadata in the project.json to know which commands should be used if installed globally.
Also Considered: exporting all, letting customers control it by splitting off packages and such.

## Location:

We do not want to use the packages location because you often clear out the packages there. Instead we will restore to a different location. To begin with we want to try and put the cmd files into the same locations as kvm, that way they are always on your path straight away.

~/.kre/bin/<cmd files>
~/.kre/bin/packages

cmd file for each exported project.json command.

## Conflicts:

There is a possibility of conflicts with this, where multiple packages define the same commands. We will special case the fact that no command can conflict with ours, such as kvm, kpm, etc. Other than that conflicts could happen.

### Conflict resolution:

* We discussed using package Id in the command name, so it's unique. Problem with that is that packages are usually long and generally for this type of utility you want short names.
	
* Discussed overwrite. This is basically a last installed wins. Potentially puts you in a weird situation if you don't know what's going on.
	
* Discussed failing with a switch to overwrite. Allows easy overwrite when you want to, but leaves you in a safer state. Should still write the packages when it fails, but not write the cmd.

We ended up thinking that failing with an option to overwrite was the best course.

### Side-by-side install

Upgrading isn't always all or nothing. One option was to opt-in to semver as part of the cmd.