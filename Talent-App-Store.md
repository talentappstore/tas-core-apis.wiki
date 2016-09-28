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

# Building an App

This section describes the basics of building an app.

## Defining an app

The first step in developing an app is to define it at [https://developer.talentappstore.com](https://developer.talentappstore.com).

First, create your developer account.

[screenshot]

Second, define your app. At this stage you'll just need to give it a name and shortcode.

[screenshot]

You haven't written any code yet, but your app is ready to be installed (it just won't do anything much). Its not publicly listed, so no-one but you can see it.

## Creating a tenant

Log in to [https://www.talentappstore.com](https://www.talentappstore.com) and create an account.

[screenshot]

Next, create a tenant.

[screenshot]

After creating the tenant, you'll see the installed apps for your tenant. You'll see that TAS has installed a couple of apps for you - the storefront (even this is an app), and an identity app.

You can now browse the available apps in the store. You can see publicly listed apps and your own apps (i.e., those apps created by a developer with the same account as the tenant).

[screenshot]

## Installing an app

Go to the storefront for your tenant.

You can now browse the available apps in the store.

Click on the app you want to install. You'll see a page showing you the APIs that the app will produce and consume.

[screenshot]

Click to complete the installation.

[screenshot]

You can uninstall the app, then reinstall it again if you like.

## Deploying an app behind the proxy

Securely producing or consuming APIs or performing SSO in a multitenanted environment like TAS is complex, involving HMAC, OAuth, and SAML, and associated cryptographic processing. Some platforms use SDKs, or libraries, to shield your application code from this sort of complexity.

However a design goal for TAS is to support every platform and programming language, not just a selected few.

So instead of SDKs, TAS provides you with an easily installable network proxy appliance. You adjust your networking so that your app "sits behind" the proxy. The proxy intercepts incoming API calls and web requests to your app, and verifies and enforces security. Likewise, outgoing API calls from your app flow through the proxy, which attaches security information (e.g. the Authorization request header).

The TAS proxy can be hosted locally (e.g. in a docker container hosted adjacent to your app) or for convenience TAS provides a hosted implementation at [http://tazzy.io](http://tazzy.io).

The hosted proxy provides the fastest and easiest way to get apps up and running. The hosted proxy is definitely not suitable for production however - before your app hits the big time, you'll need to run the proxy locally, both for security and performance reasons.

Using the hosted proxy helps you get building your app quickly in another way too - you can use its domain ([tazzy.io](tazzy.io)) to front end your app, meaning you don't even need to buy a domain just yet (of course you'll want to sooner or later, along with an SSL cert).

[screenshot of [tazzy.io](tazzy.io)]

## Producing a web page

Once your app is hosted behind the proxy, you are ready to produce a web page. All web resources served by your app are either tenant-specific or base domain.

## Base domain resources

Although your app is multitenanted, it may host non-tenant specific content at the base domain. Some developers choose to host static content (CSS files, Javascript files, images etc.) at the base domain since it is cookie free (at least for TAS cookies), making requests more network efficient. For example, CSS might be located at:

[myapp.in.tazzy.io/resources/style.css](myapp.in.tazzy.io/resources/style.css)

If your app finds the tazzy-tenant header is missing, this indicates a request for a base domain resource.

Your app cannot protect any base domain resources with SSO (since SSO is tailored for the tenant, and there is no tenant).

Your app can of course apply any other protection it wants (e.g. basic auth, pure SAML), but this takes place entirely outside TAS.

## Tenant-specific resources

The URLs for tenant-specific pages (typically most pages in your app) must use a subdomain built by prefixing the tenant name onto the base domain, like this (for tenant "acme"):

[acme.myapp.in.tazzy.io/index.html](acme.myapp.in.tazzy.io/index.html)

The proxy will handle this incoming web request by (after checking whether the resource is SSO protected) forwarding it to your app (the upstream), with the path preserved. So in this example if your app was sitting upstream of the proxy at 210.45.21.6, then the proxy would:

1. forward the above request to 210.45.21.6/index.html
2. attach the "tazzy-secret" request header, with the secret key of your app (which you must confirm)
3. attach the "tazzy-tenant" request header, with a value of "acme"
Your app should usually adjust its behaviour based on the incoming tazzy-tenant header, e.g. select data from its customers table for that tenant.

## Core APIs

Core APIs are between the TAS core and an app. They are fixed, relatively few in number and defined by TAS itself, and used primarily for housekeeping.

Core APIs are the only type of API call that your app gets billed for. There is no charge for API calls between apps, i.e. tenant APIs. However to make a tenant API call, under the covers the proxy may need to make a core API call on your app's behalf to fetch an OAuth token, so you may still incur a charge.

There are two types of core APIs - core-in and core-out.



