|Category | Notes |
|----------------|-------------------|
|Module Location|Feature.IPWhiteList|
|Recommended|If Needed|
|Default|On|
|Dependencies|None|
|Pipelines Targeted|HttpBeginRequest|
|Events Targeted|None|
|Site Settings|/sitecore/templates/SF/Feature/IPWhiteList/Interface Templates/_SiteWhiteListSettings|
|Page Settings|None|
|Patch Config|Feature.IPWhiteList\WhiteListing.config|
 
IIS provides an "IP Address and Domain Restrictions" module to restrict users access. This works if all the sites on that Sitecore Instance require the same IP restrictions. Even if they do, keep in mind this restriction executes before Sitecore gets a handle on the request and if this feature is misconfigured you can find yourself troubleshooting 500 level errors with no good indication as to the root cause. Duplicate entries in this file can cause this issue.
 
Instead, ASF Extends the Sitecore Configuration to support configuring IP Access Restrictions at the site level and configure both global and site specific IP Addresses and IP Ranges. To enable this feature, modify the following 2 fields within the Multi Site Configuration:
 
![ip1.png](.attachments/ip1-a8002a2d-e0a5-4477-988c-b7ec224fb678.png) 
 
The Restricted Access Page will always be exempt from the restriction and if configured any visitors not white listing will be redirected to the configured page using a 301 redirect. If omitted, you will instead get a 403 Forbidden http status returned to the client and any configured "Custom Error" for this code would be displayed.
 
When enabled, the list of valid IP addresses is the union of the ip address and ranges configured at both the global level and for that particular site.
 
 ![ip2.png](.attachments/ip2-94d43006-ea09-4527-8293-2fe02541da7e.png)
 
You can configure both a single IP and an IP ranges. A single IP allows the content author the ability to configure a single IP address that will be granted access to the site.
 
 ![ip3.png](.attachments/ip3-bbb43877-2071-496e-bbe9-0066d5195a29.png)
 
An ip range allows the content author to specify a range of IPs. If the visitors IP is anywhere in that range they will be permitted access.
 
![ip4.png](.attachments/ip4-9c250d23-5504-49b7-9ca7-20ca210593eb.png)
 
The code that evaluates the rules is implemented in a Sitecore Pipeline. It uses the Request.UserHostAddress to get the client's ip address. This is the same as the Server Variable "REMOTE_ADDR". If the client is behind a proxy server, it will be the address of the proxy server. Nothing was done to use another header such as Forwarded For.
 
