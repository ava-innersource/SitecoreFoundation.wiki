|Category | Notes |
|----------------|-------------------|
|Module Location|Feature.Robots|
|Recommended|Yes|
|Default|On|
|Dependencies|None|
|Pipelines Targeted|HttpBeginRequest|
|Events Targeted|None|
|Site Settings|/sitecore/templates/SF/Feature/Robots/Interface Templates/_SiteRobotsSettings|
|Page Settings|None|
|Patch Config|Feature.Robots\Robots.config|
 
This feature enables management of robots.txt and humans.txt within Sitecore. It adds a Site Setting field that points to a separate Robots configuration item in case you want multiple sites to leverage the same set of robots settings.
 
![r1.png](.attachments/r1-d94d6cd6-38fc-49aa-8a4e-eaf69613187d.png)
 
The actual robots item allows you to specify the content of the robotx.txt and Humans.txt content as well as disable their rendering if desired.
 
 ![r2.png](.attachments/r2-84e3386c-720b-447e-8ffe-c91f38f2c3ac.png)
