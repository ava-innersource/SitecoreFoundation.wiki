|Category | Notes |
|----------------|-------------------|
|Module Location|Feature.Redirection|
|Recommended|Yes|
|Default|On|
|Dependencies|None|
|Pipelines Targeted|HttpBeginRequest|
|Events Targeted|None|
|Site Settings|/sitecore/templates/SF/Feature/Redirection/Interface Templates/_SiteRedirectionSettings|
|Page Settings|None|
|Patch Config|Feature.Redirection\Redirection|
 
This feature supports two common use cases. Implementing 301 Redirect Rules and making it easy to force https and www to be in the path of the url. For the later, we make it very easy to configure through Site Configuration
 
![rm1.png](.attachments/rm1-d3e385b7-a8f7-4b91-a12f-109d3e64c512.png) 
 
To make it easy to keep this configured and bypass it for local development, we have implemented two custom Sitecore Settings that can be used to disable this redirection in your local environment. Simply Set "SF.IgnoreForceHttps" and "SF.IgnoreForceWWW" to true and these rules will not apply.
 
When it comes to managing redirect rules you have a couple of options with Sitecore. You can leverage the IIS Url Rewrite module which allows you to manage rules in a clunky UI or xml configuration file. Note this file is unforgiving if you manually edit it incorrectly. (Dupes can cause 500 level errors with little hints as to the issue logged anywhere)
 
![rm2.jpg](.attachments/rm2-1a5d09eb-d2e0-4f9a-8076-6745b73b7547.jpg)
 
For Sitecore, there are a number of modules that allow you to manage rule in Sitecore instead of in configuration files. One of the more popular one is the 301 redirect module, found in the sitecore marketplace:
https://marketplace.sitecore.net/Modules/301_Redirect_module.aspx?sc_lang=en
 
Both approaches, use a global set of rules that apply to every request. To better fit ASF, we have implemented it such that each site can maintain a list of redirection rules. The foundation branch templates have been updated to include an additional "Redirection rules" folder under the Site Configuration Item.
 
![rm3.png](.attachments/rm3-647d78d2-864c-4b81-bd2a-d3c1f3bbc717.png)
 
Currently it supports two rule types: Redirect Url which Supports Exact Match
 
![rm4.png](.attachments/rm4-f31e6452-5a6a-485e-bd31-575490c98198.png)

Note the target item is a drop link field so you can specify exactly what item to redirect to. It supports pages and Media Library Items and will preserve any query string parameters attached to the requested url.
 
The second type is called Redirect Pattern which fully supports Regex. It actually supports two types of Target Patterns: Patterns that target Sitecore Items:
 
![rm5.png](.attachments/rm5-afe26848-5550-46ab-bd28-94385b65c1a4.png)
 
Note the target expression will resolve to the path to a sitecore Item. Query string parameters will be appended per the expression once the actual url is resolved
 
It also supports fully qualified Url expressions:
 
![rm6.png](.attachments/rm6-e194776e-f778-4ebe-9674-288833fd6fbd.png)

Note that to avoid performance hits on the sites these rules only kick off if the Item is not found by the normal Item resolver. The pipeline component that manages it is actually configured after the Item Resolver. Since this approach couples rules to each site, only those rules configured for a site will be tested, which is more efficient than grouping/running rules for every request at a global level.
 
**Additional Enhancements.**

This feature has been extended to support a disable flag, the ability to select type of redirect and the ability to trigger a goal when the redirect is triggered.

![rm7.png](.attachments/rm7-edf484d1-7673-45bf-b3af-3bc17953f5d2.png)

**How to redirect other extensions**
 
(taken from https://github.com/thecadams/301RedirectModule#how-to-redirect-other-extensions, but applies equally to this custom module
 
Add the extension mapping in IIS for your site.
 
Go to properties for your site, Home Directory, Configuration button, Mappings tab, Add...
 
Executable: C:\WINDOWS\Microsoft.NET\Framework\v4.0.30319\aspnet_isapi.dll
 
Note: The above path will be different for you if you use x64 or a different version of .net. Just use the same path that is mapped to the .aspx extension and it will work.
 
Extension: .php
 
All Verbs
Script engine: checked
Verify that file exists: UNCHECKED (very important)
Click OK
 
Tell Sitecore to process php files:
 
Open Web.config (This is done in custom include config instead)
Do a search for: Sitecore.Pipelines.PreProcessRequest.FilterUrlExtensions
Underneath that line, there is a parameter for "Allowed extensions". Add php to the list.
DONE! Now you can add rules to this module that redirect .php files.
 
You can do this exact same process for other extension types like .html, .jpg/.gif/.png, .pdf, etc as well if you need to redirect those.
