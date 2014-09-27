One of the plugable components in the stack is the server. Different servers may offer different functionality, performance, scale, etc..  Here are the servers that the team works on and why you might use them.

### Microsoft.AspNet.Loader.IIS (Helios)
- This server loads applications inside IIS and integrates with other IIS modules.
- It bypasses the System.Web infrastructure and significantly boosts performance.
- It benefits from IIS's support for Windows authentication, static files, etc..
- Note that an early version of this component was built to integrate with the Katana/OWIN infrastructure, but now it uses the ASP.NET vNext infrastructure.

### Microsoft.AspNet.Server.WebListener (WebListener)
- This server can be loaded by Microsoft.AspNet.Hosting for use outside of IIS in applications, services, worker roles, etc..
- It runs directly on the Http.Sys kernel driver with little overhead.
- It benefits from Http.Sys's support for port sharing, Windows authentication, etc..

### Microsoft.AspNet.Server.Kestrel (Kestrel)
- This server can be loaded by Microsoft.AspNet.Hosting for use outside of IIS.
- It is designed to work cross platform on Windows, Mac, and Linux, primarily for development purposes.