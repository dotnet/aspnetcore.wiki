As there will be no offline cache in 3.0 release, some of the templates will require internet connection for working properly The following table represents the list of the ASP.NET Core project templates and their support for offline project creation.

|Template   |MS deps only|Shared Framework deps only|Works offline|Works offline (no Auth)
|---------------------|---------------|--------------------------------|------|------
|EmptyWeb|Yes|Yes|Yes|Yes
|RazorClassLibrary|Yes|Yes|Yes|Yes
|RazorComponents|Bootstrap, OpenIconic|No, "Microsoft.AspNetCore.Components.Build"|No|No
|RazorPages|NewtonsoftJSON, Sqlite, jquery, jquery-validation, bootstrap|Newtonsoft, Sqlite, Identity.UI, etc|No|Yes
|Mvc|Newtonsoft, Sqlite, jquery, jquery-validation, bootstrap|Newtonsoft, sqlite, identity.UI, etc|No|Yes
|WebAPI|AzureAD.UI, AzureADB2C.UI, Newtonsoft|<<<|No|Yes
|Angular|Tons of javascript|Tons of javascript|No|No
|React|Tons of javascript|Tons of javascript|No|No
|React-Redux|Tons of javascript|Tons of javascript|No|No