TAS charges developers based on actual core API usage by their apps:

* $US0.001 (one tenth of a cent) per core API call consumed or produced
* $US0.02 (2 cents) per user authentication
Note that the per-API call is for core APIs only. There are no charges for API calls between apps.

App developers maintain their own commercial relationships with the tenants that install their apps and are free to charge customers in any way they choose. TAS does not act as a billing agent or commercial intermediary between developers and tenants.

TAS requires that tenants agree to the TAS terms of service, but does not currently charge any fees to tenants.

While TAS is in beta all the above fees are waived. TAS may impose throttling to prevent excessive resource consumption by apps but this will not affect well written apps. Please contact us at support@aotal.com if you are experiencing issues with throttling.

TAS is not an ESB (Enterprise Service Bus) like Mulestoft or WSO2. API traffic flows directly between apps, and does not pass through any central server. TAS is not a bottleneck or a point of failure.

TAS is not an IdP (identity provider) like OpenAM, WSO2 or OneLogin. TAS allows tenants to hook up their own chosen SAML IdPs and/or popular OpenID-based platforms such as Google, LinkedIn or Facebook, and to augment with additional rules (e.g. only users with email addresses like *@acme.com can log in). TAS acts as a SAML proxy so that your app (acting as a SAML service provider) sees a single, unchanging IdP which handles authentications for your app.

TAS is not an API gateway, like Mashape Kong or Axway. Since API calls flow directly between apps, and do not pass through TAS, you might still want to place your app behind some API gateway to achieve rate limiting, analytics/metrics capture and logging, security filtering (checking the content on incoming messages for attacks), or redirection/traffic routing to different endpoints in your own infrastructure depending on the sender or the request. TAS does provide API gateway behaviour related to access control, for example the context for verifying OAuth tokens.






