## What is Talent App Store?

Talent App Store is an open platform where customers can install pre-integrated Human Resources SaaS microservices - aka apps - into an agile HR technology stack, protected by the strongest security in the industry.

We originally built Talent App Store to make integrations with the SnapHire recruitment platform faster and easier for Java-based microservices.

We quickly heard from our customers that TAS should be opened to all HR software, and should support all development platforms, and all developers, so that's what we did.

If you're an HR software developer, TAS adds a complete, secure multitenant user identity and RESTful API layer to your software in a few minutes. You develop your app in any technology you want, and host it wherever you like. Once your app is complete, any of the hundreds of TAS tenants can click to install it into their HR technology stack in seconds - without any involvement from you.

# Concepts

To the app developer, TAS works like this:

You define your app at [developer.talentappstore.com](developer.talentappstore.com), including details of each RESTful API that your app consumes or produces.

You code your app in any programming language, and host it on the hosting platform of your choice.

A tenant (customer) finds your app at the storefront at www.talentappstore.com and clicks to install it.

The TAS core sends a provisioning message to your app, alerting it to the new customer. Your app might insert into the customers table, spin up a new docker container, create a record in your billing platform, or whatever.

Your app is now live for the tenant. It can now start communicating through RESTful APIs with the other apps that the tenant has already installed.

Your app's user interface can now start responding to the tenant's users. Users can browse the web pages of your app, directly or within larger web pages served up from multiple apps, all working collaboratively on behalf of the tenant.

## What it's not

We designed TAS to be as thin as possible - to do just what's needed to allow HR SaaS microservices to work together, and no more. Being thin brings other benefits as well, including a smaller attack surface to protect, and no performance impact due to central servers.

TAS is not centralised around a single large software product. Where platforms like [Force.com](Force.com) exist to allow developers to create multitenant add-on applications that integrate into the main [Salesforce.com](Salesforce.com) application, in TAS, all apps are equal. There is no "main" application, just apps calling APIs on each other and protecting their resources via SSO. App developers can use existing APIs, or define their own.

TAS is not a programming language or a framework. You write your apps in your language of choice, be it .NET, Java, php, python/django, golang, Clojure, Grails or any other modern web platform, store your data in your chosen database, and produce and consume RESTful APIs using your framework of choice.

TAS does not provide SDKs or libraries. Instead, apps embed or use a hosted TAS network proxy, which shields the app from dealing with security and cryptography.

TAS is not an IaaS (like AWS) or a hosting platform or PaaS (like Salesforce's [Force.com](Force.com)). You host your app on your own infrastructure.

# Pricing & Commercials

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


