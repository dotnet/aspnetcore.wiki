##Core Principles

There are a number of principles that have contributed to shaping the runtime:

* The runtime should be as self-contained as possible. Until the runtime has walked the application dependency tree of your application it cannot know which of the Core CLR packages you want to use, so it cannot load any of them before that. In practice there are some packages that are pinned by the DNX, but we are working to reduce the number of them.
* Dependency Injection through the entire stack. DI is a core part of the KRuntime, and all libraries we build on top of it.

##Layering

[[/images/dnxDiagram.png|alt=DNX layer diagram]]

###Layer 0 : Native Process

This is a very thin layer whose responsibility is to find and call the CLR Native host, passing arguments given to the process to the native host to be used by the rest of the stack.
An example of this layer is DNX.exe included in the DNX package. DNX.exe would be used for scenarios such as self-host or building and running from the command line.

####DNX usage:

dnx.exe **<path to project.json>** **<command to run>**
e.g. `dnx . web` to run the web command of the project.json in the current directory.

The above syntax is actually sugar for the following expanded parameters:

dnx.exe **--lib** {paths} **--appbase** {path} **[ProgramName]**
*	**--lib** {paths}  :  Known paths where compiled assembly dll files will load from. These directories are the locations that the Managed Entry Point, Layer 2, can load assemblies from.
*	**--appbase** {path} : Base directory for application, defaults to %CD%
*	**[ProgramName]** : This is the name of an assembly that is in the –lib path or a dll that contains Program::Main, defaults to appbase\project.json name. In most cases this name is the application host (Microsoft.Net.ApplicationHost) that contains the loader chain. However, if your application has an entry point and it, as well as all of its dependencies, is compiled into assemblies in **--lib** then you can just put the assembly name with the entry point. This skips the loader chain completely and boots your app.

Most of these switches are used by higher pieces of the stack or derived when you pass the first syntax we showed.

###Layer 1 : CLR Native Host

This layer specific to the version of the CLR that you are using and has two main responsibilities:

1. Boot the CLR, how this is achieved depends on the version of the CLR. For Core CLR the process involves loading coreclr.dll, configuring and starting the runtime, and creating the AppDomain that all managed code will run in.

2. Calling the Managed Entry Point, Layer 2. When the entry point of the Native Host returns this process will then cleanup and shutdown the CLR. i.e unload the app domain and stop the runtime.

###Layer 2 : Managed Entry Point

This layer is the first layer that is written in managed code, it is responsible for:

1. Creating the LoaderContainer that will contain the required ILoaders. An ILoader is responsible for loading an assembly by name. When the CLR asks for an assembly to be resolved the LoaderContainer will resolve the required assembly using its ILoaders. 

2. Provide the root ILoader that will load assemblies, and satisfy dependencies, from the provided **--lib** provided when running the native process. This is usually the DNX package itself.

3. Call the main entry point of the provided program. 

###Layer 3: Application host / Application

If a user compiles their entire application to assemblies on disk in the **libpath** then this layer is your application. To do this you pass the name of the assembly containing your applications entry point in the **[ProgramName]** argument and layer 2 will invoke it directly. However, in all other scenarios you would use an application host to resolve app dependencies and run your app. 
Microsoft.Net.ApplicationHost is the application host provided in the runtime, and has a few responsibilities:

1. Walks the dependencies in the project.json and builds up the closure of dependencies the app will use. The dependency walking logic is described in more detail in the [dependency resolution documentation](https://github.com/aspnet/Home/wiki/Dependency-Resolution) 

2. Adds an ILoader to the LoaderContainer that can load assemblies from various sources, NuGet, Roslyn, etc. 

3. Calls the entry point of the assembly whose name is given as the next argument to the native process

###Layer 4 : Application

As the name says, this is the developer’s application code when running on the application host.
