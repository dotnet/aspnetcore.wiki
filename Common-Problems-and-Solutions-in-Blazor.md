There are certain types of common problems, which customers face quite often, especially when they're just starting learning Blazor. This page is designed to list out this common problems and their solutions.

## <a name="prereqs">Prerequisites</a> (Applicable while .Net Core 3.0 SDK is in Preview)
The most common issue customers are facing, is using the wrong version of VS. Blazor requires the use of the most recent [VS 2019 Preview](https://visualstudio.microsoft.com/vs/preview/) release with the most recent [.Net Core 3.0 Preview SDK](https://dotnet.microsoft.com/download/dotnet-core/3.0). Running an older version of .Net Core SDK 3.0 targeting app, using a newer VS preview release is not explicitly supported. Some customers have had luck running this, but this is not something we support.

### Problem: <a name="redsquiggles">Red squiggly lines under components in the editor</a>
When opening a `.razor` file in an editor, the UI shows red squiggly lines under components and there are many errors in the `Errors` pane. The project, however, builds and runs correctly, when using dotnet CLI.

#### Solution
This is caused by usage of the incorrect version of the Visual Studio. Please read the [Prerequsites](#prereqs) section above for the correct versions.

### Problem: <a name="intemittentdisconnnects">Intermittent disconnections in Server Side Blazor</a>
There are multiple situations, where you can observe intermittent disconnects, all of which are related to absence of `WebSocket`- supporting connection. The below list represents situations where this can happen:
- Operating Chrome in Lite mode, when running using HTTP (not HTTPS). See https://github.com/aspnet/AspNetCore/issues/13843 for more details

#### Problem: unable to debug Blazor client-side application

#### Solution
We have instructions on how to enable debugging for Blazor WASM available at: https://docs.microsoft.com/en-us/aspnet/core/blazor/debug?view=aspnetcore-3.0.
Please make sure you close all browser tabs/windows before you enable remote debugging.

#### Problem: Blazor WASM restrictions

#### Solution: Blazor WASM application will successfully compile, while referencing any .NET Standard libraries. However, you may receive some errors during runtime due to the restrictions of the browser security sandbox the app is running in. For example, browsers do not allow making arbitrary network connections, interacting directly with the file system or running native code. If a library you're using tries to do any of these things, the app will fail with `System.PlatformNotSupportedException` error. 