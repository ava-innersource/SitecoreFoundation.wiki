These are the tools and practices currently used by the development team in SitecoreFoundation:

Required
* [Sitecore XP 8.2 rev. 170614 (update 4)](https://dev.sitecore.net/Downloads/Sitecore_Experience_Platform/82/Sitecore_Experience_Platform_82_Update4.aspx)
* Development: Visual Studio **2015** and .NET 4.6 (Search extensions and install)
  * Extension: Web Compiler
  * Extension: EditorConfig
* Package management: 
  * NuGet
    * [Sitecore NuGet Feed must be configured](https://doc.sitecore.net/sitecore_experience_platform/developing/developing_with_sitecore/sitecore_public_nuget_packages_faq)
  * [Node (npm)](https://nodejs.org/) 
  * [Bower](https://www.bower.io/)
  * [Windows Build Tools (npm package)](https://www.npmjs.com/package/windows-build-tools)
* [Sitecore Data Exchange Framework](https://dev.sitecore.net/Downloads/Data_Exchange_Framework/1x/Data_Exchange_Framework_1_4.aspx) - Prereq 1.4 
  * For DB Tenant Testing: [Contoso Retail DW](https://www.microsoft.com/en-us/download/details.aspx?id=18279)
* Build scripts: [Gulp](http://gulpjs.com/)
* Item serialisation: [Unicorn](https://github.com/kamsar/Unicorn)
  * Windows PowerShell 4.0 + (Requirement to Synch Unicorn via Gulp Task)

Optional
* Sitecore tools: 
  * [Sitecore Instance Manager](https://marketplace.sitecore.net/modules/sitecore_instance_manager.aspx) 
  * Sitecore Rocks (optional)
currently.
* For DXF Tenant Testing: [Contoso Retail Data Warehouse](https://www.microsoft.com/en-us/download/details.aspx?id=18279)
  (Note that you'll need to add a user ID/Update the Endpoint configuration for testing)
