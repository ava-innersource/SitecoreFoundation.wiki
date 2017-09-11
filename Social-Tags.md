|Category | Notes |
|----------------|-------------------|
|Module Location|Feature.SocialTags|
|Recommended|Yes If needed.|
|Default|On|
|Dependencies|Ribbon Field Editor needed for Ribbon Support|
|Pipelines Targeted|None|
|Events Targeted|None|
|Site Settings|/sitecore/templates/SF/Feature/Social/Interface Templates/_SiteSocialSettings, /sitecore/templates/SF/Feature/Social/Interface Templates/_SiteFacebookSettings, /sitecore/templates/SF/Feature/Social/Interface Templates/_SiteTwitterSettings, /sitecore/templates/SF/Feature/Social/Interface Templates/_SiteGooglePlusSettings|
|Page Settings|/sitecore/templates/SF/Feature/Social/Interface Templates/_PageSocialSettings, /sitecore/templates/SF/Feature/Social/Interface Templates/_PageFacebookSettings, |/sitecore/templates/SF/Feature/Social/Interface Templates/_PageTwitterSettings, |/sitecore/templates/SF/Feature/Social/Interface Templates/_PageGooglePlusSettings|
|Patch Config|None|
 
Similar to meta tags, social networks allow for certain meta tags that control how that page displays when shared on that social network. While Facebook has embraced Open Graph format of this meta data and both Google and Twitter generally read these tags, each has also defined their own meta data format. To meet these needs, we have defined templates for each social network which can be inherited by your page templates to enable content authors to inject the meta data in the proper format. 
 
Additionally we provide global defaults for these tags. Please review them and set them when appropriate.
 
![st1.png](.attachments/st1-55910595-61be-419a-a514-4e61739446e9.png)
 
Since many of these fields are similar, we do support using "$field" syntax to automatically use the value of content in another field (This is not recursive).
 
At the page level, you can manage this meta data for each network independently either in the content editor or through the experience editor through our custom ribbon buttons for each network.
 
![st2.png](.attachments/st2-b91d4498-9311-45ad-a14e-a721a79981f0.png)