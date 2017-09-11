|Category | Notes |
|----------------|-------------------|
|Module Location|Feature.Sitemap|
|Recommended|Yes|
|Default|On|
|Dependencies|Requires Cache Cleaner to flush on publish|
|Ribbon Field Editor for Ribbon Buttons|
|Pipelines Targeted|HttpBeginRequest|
|Events Targeted|None |
|Site Settings|/sitecore/templates/SF/Feature/SiteMap/_SiteSiteMapSettings|
|Page Settings|/sitecore/templates/SF/Feature/SiteMap/_PageSitemapSettings, /sitecore/templates/SF/Feature/SiteMap/_PageVideoSiteMapSettings|
|Patch Config|Feature.Sitemap/Sitemap.config|
 
Another common need for Sites is the implementation of an XML Sitemap that can be indexed by google. Our approach spiders the site dynamically (with caching for performance).  We allow for global settings to be set at the site level and allow additional settings to be made at the page level and even support both Video and Image site map data. 
 
At the site level, you specify the root for the indexing as well as default priority and change frequency for all pages.
 
![sm1.png](.attachments/sm1-20a07589-3a11-45fc-9b0b-67b80acf7b03.png) 
 
At the page level you can specify overrides and even hide the page from the sitemap if desired
 
![sm2.png](.attachments/sm2-189bb587-cd78-46c7-9202-a2cd0234f6e7.png)
 
At the page level you can specify image if you want them to show up using image sitemap syntax in the sitemap. Note that the title will be mapped to tile and description will be mapped to caption.  
 
![sm3.png](.attachments/sm3-f557bc9b-c790-49fb-8a28-b1db2d15eb8c.png)
 
There are also many fields to support video sitemaps as well. Be sure to enable it by checking "Has Video" and providing the appropriate detail.
 
 ![sm4.png](.attachments/sm4-c48b5213-5083-4dfd-b334-d6b543859709.png)
