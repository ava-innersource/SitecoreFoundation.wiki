|Category | Notes |
|----------------|-------------------|
|Module Location|Feature.MetaTags|
|Recommended|Yes|
|Default|On|
|Dependencies|Foundation.Shell (For Ribbon Button Addons)|
|Pipelines Targeted|None|
|Events Targeted|None|
|Site Settings|/sitecore/templates/SF/Feature/MetaTags/Interface Templates/_SiteMetaTagSettings|
|Page Settings|/sitecore/templates/SF/Feature/MetaTags/Interface Templates/_PageMetaTagSettings|
|Patch Config|None|
 
To properly support common meta tags and other values like Page Title and Canoncial Url, we have implemented template that can be added to Site Configuration and your Page Template .
 
Site wide settings can be used to define prefixes, suffixes and defaults for all pages.
 
 ![mt1.png](.attachments/mt1-2c2d8c82-30ef-421c-a1db-1680d7ed7911.png)
 
Page Settings set the values explicitly and can even be set to ignore the site settings if needed.

![mt2.png](.attachments/mt2-b273ecbb-f32b-47bc-9711-24593f44fc36.png)
 
These Page Fields are even accessible in the experience editor using a custom Experience Editor Ribbon button.
 
![mt3.png](.attachments/mt3-2bd5b166-ee25-455a-ad60-4980d35393f3.png)
 
To ensure these get rendered properly, ensure your layout calls the Html Helper "GetMetaTags"
 
![mt4.png](.attachments/mt4-19f67647-fa4b-46ee-988f-ae9ed6ff3e47.png)