|Category | Notes |
|----------------|-------------------|
|Module Location|Feature.Favicon|
|Recommended|Yes|
|Default|On|
|Dependencies|None|
|Pipelines Targeted|httpRequestBegin|
|Events Targeted|None|
|Site Settings|/sitecore/templates/SF/Feature/Favicon/Interface Templates/_SiteFaviconSettings|
|Page Settings|None|
|Patch Config|Feature.Favicon\Favicon.config|

 
Out of the box, it is difficult to return separate resources per site in a Sitecore Multi Site environment. This features enables Sites to configure a specific icon from the media library to serve when the favico.ico is requested for a given site. Ensure your site configuration inherits the favicon settings template, and configure it  in the multi site settings section. 

![fav1.png](.attachments/fav1-06d3e7c4-3149-46cf-a4ee-99552334533c.png)