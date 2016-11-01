We designed TAS to be as thin as possible - to do just what's needed to allow HR SaaS microservices to work together, and no more.

Being thin brings other benefits as well, including a smaller attack surface to protect, and no performance impact due to central servers.

TAS is not centralised around a single large software product. Where platforms like [Force.com](Force.com) exist to allow developers to create multitenant add-on applications that integrate into the main [Salesforce.com](Salesforce.com) application, in TAS, all apps are equal. There is no "main" application, just apps calling APIs on each other and protecting their resources via SSO. App developers can use existing APIs, or define their own.

TAS is not a programming language or a framework. You write your apps in your language of choice, be it .NET, Java, php, python/django, golang, Clojure, Grails or any other modern web platform, store your data in your chosen database, and produce and consume RESTful APIs using your framework of choice.

TAS does not provide SDKs or libraries. Instead, apps embed or use a hosted TAS network proxy, which shields the app from dealing with security and cryptography.

TAS is not an IaaS (like AWS) or a hosting platform or PaaS (like Salesforce's [Force.com](Force.com)). You host your app on your own infrastructure.

TAS is not an ESB (Enterprise Service Bus) like Mulestoft or WSO2. API traffic flows directly between apps, and does not pass through any central server. TAS is not a bottleneck or a point of failure.

TAS is not an IdP (identity provider) like OpenAM, WSO2 or OneLogin. TAS allows tenants to hook up their own chosen SAML IdPs and/or popular OpenID-based platforms such as Google, LinkedIn or Facebook, and to augment with additional rules (e.g. only users with email addresses like *@acme.com can log in). TAS acts as a SAML proxy so that your app (acting as a SAML service provider) sees a single, unchanging IdP which handles authentications for your app.

TAS is not an API gateway, like Mashape Kong or Axway. Since API calls flow directly between apps, and do not pass through TAS, you might still want to place your app behind some API gateway to achieve rate limiting, analytics/metrics capture and logging, security filtering (checking the content on incoming messages for attacks), or redirection/traffic routing to different endpoints in your own infrastructure depending on the sender or the request. TAS does provide API gateway behaviour related to access control, for example the context for verifying OAuth tokens.
