|Category | Notes |
|----------------|-------------------|
Module Location|Foundation.Multisite|
|Recommended|Yes|
|Default|On|
|Dependencies|None|
|Pipelines Targeted|httpRequestBegin, replaces Sitecore: ExecuteRequest pipeline|
|Events Targeted|None|
|Site Settings|/sitecore/templates/SF/Foundation/Multisite/Interface Templates/_MultisitePageSettings|
|Page Settings|None|
|Patch Config|Foundation.Multisite\MultisitePageConfiguration.config|
 

 
Out of the box, Sitecore will redirect to pages for Item not found, layout not found, No Access and Login pages based on a global Site Setting. This is problematic in multi site solutions, so we have replaced this functionality with custom ones configurable at the site level through the use of custom Site Settings. 
 
 ![eh1.png](.attachments/eh1-f6e1e9fd-f74d-493f-97d6-6f398de8bf40.png)
 
Note that Error Redirection is not supported by the Execute Pipeline, but instead leverages ASP.Net Error Handling. To get that feature to work properly, the ASP.Net Error should point to our custom Error Page, which uses the SiteConfiguration to redirect to the configured error page. 
