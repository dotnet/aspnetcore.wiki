# Create package for deploying
## _Using VS Tooling:_
Simply deploy to the file system using Visual Studio “14” publish. See details [here](http://blogs.msdn.com/b/webdev/archive/2014/06/03/announcing-web-features-in-visual-studio-14-ctp.aspx) under the section “Publish supports Azure website and file system”. 
## _Using Command-line:_
* The command 'kpm' is used to pack the project along with the runtime to be deployed on the server. 'kpm is available only on Desktop CLR and hence make sure it is in your current path or use the complete path.
* On the command line navigate to web application root, the folder with project.json.
* Run 'kpm pack --out &lt;output folder&gt; --runtime &lt;the alias of runtime you want to run against&gt;. Example 'kpm pack --out C:\temp --runtime KRE-svr50-x86.0.1-alpha-build-0443'.
* The runtime should be the alias of the one you want to run against in Azure. Make sure this is the one that is in the k.ini file. It can be different from the one currently in the path but should be installed on the machine.

# Deploy to Azure
* In the Azure portal create a new website
* Overriding settings/connection strings from azure portal:
* If your app has connection strings, create SQL database(s) linked with the above created website. In the 'Configure' section of the application, provide the names for the connection strings as present in the config file of the web application. These will override the one shipped with the application and the subsequent data is stored in the linked databases.
* If your app has any general settings, create app settings from the portal with the same name. Value of this will override the one in your local config. 
* Connect to the website FTP folder using any FTP client.
* Copy the contents in the &lt;output folder&gt; folder under site/wwwroot of the website.
* In the portal, we need to configure the website root to be site/wwwroot/&lt;app name&gt;. This can be done in the 'Configure' page in the bottom section. Make the above change in the site root.
* Browse to website root to see if you can access the Home page. 

**Note:** If you are deploying to any other server the same instructions as above should work as long as you have .Net 4.5.1 installed.