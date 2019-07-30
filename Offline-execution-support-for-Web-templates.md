As there will be no offline cache in 3.0 release, some of the templates will require internet connection for working properly (at least in the preview releases). The following table represents the list of the ASP.NET Core project templates and their support for offline project creation as of 3.0-preview3 release.

|Template   |MS deps only|Shared Framework deps only|Works offline
|---------------------|---------------|--------------------------------|------
|EmptyWeb|Yes|Yes|Yes
|RazorClassLibrary --support-pages-and-views true|Yes|Yes|Yes
|RazorClassLibrary --support-pages-and-views false|Yes|No, Microsoft.AspNetCore.Components|No
|BlazorServer with Auth|EF.Sqlite or EF.SqlServer, Identity.UI, AZAD|jquery, EF.Sqlite, etc|No
|BlazorServer no Auth  |Yes|Yes|Yes
|RazorPages with Auth|Sqlite, jquery, jquery-validation, bootstrap|Sqlite, Identity.UI, etc|No
|RazorPages no Auth|Yes|Yes|Yes
|Mvc with Auth|Sqlite, jquery, jquery-validation, bootstrap|sqlite, identity.UI, etc|No
|Mvc no Auth|Yes|Yes|Yes
|WebAPI with Auth|AzureAD.UI, AzureADB2C.UI|<<<|No
|WebAPI no Auth|Yes|Yes|Yes
|Angular|Tons of javascript|Tons of javascript|No
|React|Tons of javascript|Tons of javascript|No
|React-Redux|Tons of javascript|Tons of javascript|No