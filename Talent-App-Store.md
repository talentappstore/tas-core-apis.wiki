## What is Talent App Store?

Talent App Store is an open platform where customers can install pre-integrated Human Resources SaaS microservices - aka apps - into an agile HR technology stack, protected by the strongest security in the industry.

We originally built Talent App Store to make integrations with the SnapHire recruitment platform faster and easier for Java-based microservices.

We quickly heard from our customers that TAS should be opened to all HR software, and should support all development platforms, and all developers, so that's what we did.

If you're an HR software developer, TAS adds a complete, secure multitenant user identity and RESTful API layer to your software in a few minutes. You develop your app in any technology you want, and host it wherever you like. Once your app is complete, any of the hundreds of TAS tenants can click to install it into their HR technology stack in seconds - without any involvement from you.

# Table of Contents

[What is Talent App Store](#what-is-talent-app-store)

[Concepts](#concepts)
 1.  [How it works](#how-it-works)
 2.  [What it's not](#what-its-not)

[Pricing & Commercials](#pricing--commercials)

[Building an app](#building-an-app)
 1.  [Defining an app](#defining-an-app)
 2.  [Creating a Tenant](#creating-a-tenant)
 3.  [Installing an app](#installing-an-app)
 4.  [Deploying an app behind the proxy](#deploying-an-app-behind-the-proxy)
 5.  [Producing a web page](#producing-a-web-page)
 6.  [Base domain resources](#base-domain-resources)
 7.  [Tenant-specific resources](#tenant-specific-resources)
 8.  [Core APIs](#core-apis)
 9.  [Producing a core-out API](#producing-a-core-out-api)
 10. [Consuming a core-in API](#consuming-a-core-in-api)
 11. [Installing an identity app](#installing-an-identity-app)
 12. [Protecting a web page with SSO](#protecting-a-web-page-with-sso)
 13. [Getting details for the logged in user](#getting-details-for-the-logged-in-user)
 14. [Tenant APIs](#tenant-apis)
 15. [On-behalf Tenant APIs](#on-behalf-tenant-apis)
 16. [Source of truth Tenant APIs](#source-of-truth-tenant-apis)
 17. [Non-source of Truth Tenant APIs](#non-source-of-truth-apis)
 18. [APIs produced as both SoT and non-SoT](#apis-produced-as-both-sot-and-non-sot)
 19. [Declaring a Tenant API](#declaring-that-your-app-produces-a-tenant-api)
 20. [Producing a Tenant API](#producing-a-tenant-api)
 21. [Consuming a Tenant API](#consuming-a-tenant-api)
 22. [Consuming a Tenant API as non-SoT](#consuming-a-tenant-api-as-non-sot)

[Security](#security)


# Concepts

## How it works

To the app developer, TAS works like this:

[[https://github.com/talentappstore/tas-core-apis/blob/master/docs/images/multitenant.png|alt=multitenant]]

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

[[https://github.com/talentappstore/tas-core-apis/blob/master/docs/images/buildinganapp.png]]

## Defining an app

The first step in developing an app is to define it at [https://developer.talentappstore.com](https://developer.talentappstore.com).

First, create your developer account.

[screenshot]

Second, define your app. At this stage you'll just need to give it a name and shortcode.

[screenshot]

You haven't written any code yet, but your app is ready to be installed (it just won't do anything much). Its not publicly listed, so no-one but you can see it.

## Creating a tenant

For your app to make consume or produce API calls to/from other apps, it must first be installed at a tenant. Most likely you’ll want to create your own tenant for development and testing.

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
2. attach the "**tazzy-secret**" request header, with the secret key of your app (which you must confirm)
3. attach the "**tazzy-tenant**" request header, with a value of "acme"

Your app should usually adjust its behaviour based on the incoming tazzy-tenant header, e.g. select data from its customers table for that tenant.

## Core APIs

Core APIs are between the TAS core and an app. They are fixed, relatively few in number and defined by TAS itself, and used primarily for housekeeping.

Core APIs are the only type of API call that your app gets billed for. There is no charge for API calls between apps, i.e. tenant APIs. However to make a tenant API call, under the covers the proxy may need to make a core API call on your app's behalf to fetch an OAuth token, so you may still incur a charge.

There are two types of core APIs - core-in and core-out.

## Producing a core-out API

Core-out APIs are where the TAS core calls an API on an app. For example, whenever a new tenant installs your app, the TAS core calls the core-out API call **POST /tenants/{tenant}** on your app, to alert it that it has a new customer. Your app might respond by inserting a row into its internal customers table.

Likewise when a tenant uninstalls your app, your app will receive the core-out API call **DELETE /tenants/{tenant}**. Your app might delete from the customers table, destroy a docker container hosting the tenant's non-multitenant software, etc.

The core-out APIs are detailed at [http://talentappstore.github.io/tas-core-apis/generated/coreOut.raml.html](http://talentappstore.github.io/tas-core-apis/generated/coreOut.raml.html).

The proxy handles the incoming request by performing all required security checks, and then passing the call through to your endpoint.

Your app sees request headers as below:


**tazzy-secret**
Should contain your app's secret key - reject any traffic that does not.

To produce a core-out API, mount your endpoint at /tas/core/{uri} within your app's code. For example:
````
# produce the core-out API POST /tenants/{tenant}
Put your endpoint at: /tas/core/tenants/{tenant}
````

## Consuming a core-in API

Core-in APIs are where an app makes an API call against the TAS core.

For example, an app might call **GET /tenants/{tenant}** to fetch the tenant's logo.

The core-in APIs are listed at [http://talentappstore.github.io/tas-core-apis/generated/coreIn.raml.html](http://talentappstore.github.io/tas-core-apis/generated/coreIn.raml.html).

Your app consumes core-in APIs at the location **.out.tazzy.io/core/{api}**

Your app should attach request headers as below:

**tazzy-secret**
Your app's secret key.

````
# as the app "jobboard",
# make a core API call to find out which installed apps produce GET /jobs (as non-SoT)
# for the installed tenant "acme"

curl -H "tazzy-secret: gjKUy7Y7Ehy0KgE32" \
https://jobboard.out.tazzy.io/core/routes/acme/jobboard?apiDev=tas&api=%2fjobs&sot=false
````

Response:

````
{
  "producingAppInstalls": [
      {
        "appDeveloper": "tas",
        "app": "simpleats",
        ...
      },
      {
        "appDeveloper": "greenjobs",
        "app": "hospoats",
         ...
      }
   ]
}
````

## Installing an identity app

If you're familiar with identity concepts and single sign on, you'll know that SSO platforms typically require that users, before they can use an app (i.e. a service provider or SP in the SAML vernacular), must first authenticate via an identity provider (IdP) such as Active Directory.

For employee-facing apps, this works great. When someone is first hired, a common integration is to create a record for them in the corporate IdP. From their first day on the job, the employee can log in and start using apps.

However in the world of HR software, things are more complex. We don't just have users - we also have candidates (and other classes of people as well). Just like users, candidates also need SSO (for example to seamlessly use a recruitment app, an assessment app, an automated job alerts app, etc.). But unlike users, candidates are not pre-existing in a single IdP - they might in fact create identities on the fly, by authenticating using an email address, or a Google, Facebook or LinkedIn account. Or in another common real-world case, they might authenticate as a candidate using the corporate IdP, and in doing so be treated as a special type of candidate - an internal.

TAS refers to these different classes of people as **principal types**.

The principal type acts as a boundary between your app and the tenant. Your apps deal in principal types (for example, your app requires that someone log in as a candidate before seeing certain web pages); tenants map those principal types to their own, specific IdPs (for example, the tenant says that a candidate is anyone who logs in via Google or LinkedIn).

TAS acts as a SAML proxy, so that no matter how complex the tenant's identity mappings are, your app (the SP) thinks it is working against a single IdP.

For example, developers might map their apps to principal types like this:

* a job board app might be SSO protected by **candidate**
* a talent pool search app might be SSO protected by **user**
* an app for sourcing candidates through recruitment agencies might be SSO protected by **agency**
* an app for applying for jobs might make an API call like GET /applications on behalf of a specific **candidate**

For example, tenants might map their principal types to identity providers like this (in this example, the **candidate **principal type):

* Corporate IdP, e.g. Active Directory. Everyone like this gets the internal role.
* Backdoor IdP - these people log in at a dialogue presented by TAS, but the TAS delegates the password checking to some database of identities (e.g. the users table of an ATS)
* RealMe. Since acme is an NZ public sector organization, RealMe is allowed. Marked as internal if they have an *@acme.com email.
* LinkedIn. Marked as internal if they have an *@acme.com email. Marked as alumni if they are in the LinkedIn group 'Official ACME alumni group'

## Protecting a web page with SSO

TAS allows you to protect, behind SSO, any web resources that your app serves from a tenant subdomain.

To protect your app with SSO:

1. Link your app to a principal type. Now, by default, all resources are protected by SSO - i.e. your app is completely secured.
2. Now enter a pattern into the proxy for each set of resources that you want to white-list - i.e., allow access by visitors who are not logged in.

Patterns match URLs using the following rules:

* ? matches one character
* * matches zero or more characters
* ** matches zero or more directories in a path

Examples:
* /index.html - matches /index.html only
* /public/* - matches all resources in the /public directory
* /public/*.jsp - matches all .jsp files in the /public directory
* /public/**/*.jsp - matches all .jsp files in the /public directory or any subdirectory thereof
* /public/t?st.jsp - matches /public/test.jsp but also /public/tast.jsp or /public/txst.jsp
* / - matches the home page, e.g. https://acme.theapp.com or https://acme.theapp.com/
* /**/* - matches everything (negates SSO, so not useful)

## Getting details for the logged in user

Whenever a user arrives at an SSO-protected web resource in your app, their request will include the "tazzy-saml" request header, which identifies the SAML assertion that the user authenticated with. The SAML assertion is a large XML object containing attributes describing the logged in user such as their name and email address.

Your app can pass the tazzy-saml value to a helper API in order to directly access the SAML assertion itself.

Your app should attach request headers as below:

**tazzy-secret**
Your app's secret key.
**tazzy-tenant**
The tenant the outgoing API call is for.
For example:
````
# as the app "jobboard",
# (which uses SSO as linked to the principal type "user"),
# make a helper API call to get the SAML assertion for the logged in user as passed in an incoming tazzy-saml header
# for the installed tenant "acme"

curl -H "tazzy-secret: gjKUy7Y7Ehy0KgE32" -H "tazzy-tenant: acme" \
https://jobboard.out.tazzy.io/core/tenants/assertions/byKey/1004647845538
````
### Response
````
<saml:Attribute NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:unspecified" Name="tas.personal.givenName">
  <saml:AttributeValue xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="xs:string">Fred</saml:AttributeValue>
</saml:Attribute>
<saml:Attribute NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:unspecified" Name="tas.personal.familyName">
  <saml:AttributeValue xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="xs:string">Bloggs</saml:AttributeValue>
</saml:Attribute>
<saml:Attribute NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:unspecified" Name="tas.role.internal">
  <saml:AttributeValue xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="xs:boolean">true</saml:AttributeValue>
</saml:Attribute>
````
If you just need the well-known SAML personal details and roles attributes, then you may find it easier to use a different helper API to give you just these details parsed into a JSON object.

Personal detail attributes are named "tas.personal.*", and hold the user's given (first) name, family (last) name, email and image. These might be useful for the app to customise web pages (e.g., "Welcome, Fred Bloggs"), and/or to populate user records (e.g. when doing just-in-time provisioning of users when they first log in). These attributes are of type string.

Role attributes named "tas.role.*" hold the user's membership of a given role. These might be useful for the app to do user-based authentication checks, e.g. is this person allowed to see this web page? And if so, what menu items should they see?

The tazzy-saml request header will always be passed in to SSO-protected web resources in your app.

It may also be passed in to non-protected web pages, if the user (a) previously visited a protected page, and (b) their SAML assertion from that visit has not expired.

````
# as the app "jobboard",
# (which uses SSO as linked to the principal type "user"),
# make a core in API call to parse the well-known attributes from the SAML assertion for the logged in user
# for the installed tenant "acme"
curl -H "tazzy-secret: gjKUy7Y7Ehy0KgE32" -H "tazzy-tenant: acme" \
    https://jobboard.out.tazzy.io/core/tenants/assertions/byKey/1004647845538/json
````

### Response
````
{
    "nameID": "frank@ibm.com",
    "entityID": "some other SAML info",
    "tas.personal.givenName": "Fred",
    "tas.personal.familyName": "Bloggs",
    "tas.personal.email": "fredbloggs@gmail.com",
    "tas.roles": [
        "internal"
    ]
}
````

## Tenant APIs

The RESTful APIs (like GET /jobs) that apps consume and produce on each other are called tenant APIs.

TAS is an open platform, and there is no single, definitive, sanctioned set of tenant APIs. Any developer can register tenant APIs, and any app can produce or consume any tenant APIs, regardless of who has registered them. Of course using existing, popular APIs rather than defining your own will make your app more widely useful.

Any tenant API that you register must be provided under an open source license, so that other developers can freely use your API in their apps without legal encumberance.

Registering an API involves specifying its:

* URI template, e.g. /openings

* supported http methods, e.g. POST, HEAD, GET, DELETE, etc.

* whether the API is on-behalf or not (anonymous)

## On-behalf Tenant APIs

Tenant APIs in TAS are either anonymous, or on-behalf.

Anonymous APIs are just standard APIs. For example, the **GET /applications** API might provide a list of job applications. Any app that consumes **GET /applications** gains access to every job application ever made to the tenant. A tenant would probably think carefully before installing any app that consumes **GET /applications** because of the wide access they are granting.

On-behalf APIs are associated with a logged in user. Their URIs often include "me", "my" or "this".

For example, the **GET /my/applications** API might provide the list of job applications as made just by the logged in candidate.

On-behalf APIs are inherently safer and expose tenants to less risk in the event of a hack.

For example if your app that consumes **GET /applications** is hacked, the attacker potentially has access to the tenant's entire candidate database. That might include the personal information of tens or hundreds of thousands of people who expressed interest in a job at the tenant at any time over a period of years.

On the other hand if your app that consumes **GET /my/applications** is hacked, the attacker only has access to the details of any candidate who actually logs into your app during the period that it is hacked (or technically, since on behalf API calls can be chained, who logs into some other app that makes an on behalf API call into your app while it is hacked). This greatly reduces the security exposure to the tenant in the event of a successful attack. In a large organization, the difference could be between a breach of millions of people's personal data against a few hundred or thousand.

TAS ensures that any call to an on-behalf API always starts from a valid login somewhere up the chain. There is no way for an app to forge the logged in identity.

Apps that produce on-behalf APIs can access the details of the logged in user via the tazzy-saml request header. In the example of **GET /my/applications**, the app producing the API would probably use the logged in candidate's details to directly query the applications database table.

## Source of truth tenant APIs

When your app produces any tenant API it does so either as "source of truth" (SoT), or not (non-SoT).

Producing an API as source of truth means that your app is acting as the definitive source (i.e., the master record) for that API.

There are many natural sources of truth in HR apps, e.g. for job openings, candidates, job applications, job board postings, onboardings events, employee referrals, etc.

Since there can be only one master record, a tenant can only install one app that acts as source of truth for a given API.

For example, an app like an applicant tracking system would probably produce the tenant API **GET /candidates** as source of truth, since it holds the master table for all of the tenant's candidates.

It is usually easier for other apps to consume SoT APIs. For example any app that wants a list of all candidates simply consumes **GET /candidates** - it does not need to know which app actually produces the API, or deal with somehow merging multiple sets of candidates, dealing with duplicates, etc.

## Non-source of truth APIs

APIs can also be produced as non-source of truth (non-SoT).

A tenant can install multiple apps that produce a given API, as long as they all do so as non-SoT.

For example, the tenant API **POST /jobs/{job}/deltaPings** can be produced by any app that wants to be alerted about changes to the tenant's jobs. This could include many apps - e.g. a job board app, a job alerts email app, a mobile push app that sends new jobs to a candidate's smart watch, etc.

Each of those apps would produce **POST /jobs/{job}/deltaPings** as non-SoT. This allows them all to coexist at a single tenant.

## APIs produced as both SoT and non-SoT

Often it makes sense for a tenant to install one app that produces an API as SoT, and multiple apps that produce the same API as non-SoT.

For example, a tenant may install:

* an ATS app that produces **GET /categories** as SoT (since the tenant has a single set of job skills that apply to their business, like IT, Finance, Marketing, etc.)

* a number of job board apps that produce **GET /categories** as non-SoT (since each job board has its own distinct set of skills, unique to that board rather than to any single tenant)

A tenant might then install a mapper app that would maintain mappings between the tenant's categories, and the categories of each job board the tenant posts their jobs to. The mapper app would consume the **GET /categories** API as SoT and as non-SoT.

## Declaring that your app produces a tenant API

TBD

## Producing a tenant API

Inside your app's code, mount your tenant API endpoint at /tas/devs/{dev}{api}.

Your app sees request headers as below:

**tazzy-secret**
Should contain your app's secret key - reject any traffic that does not.
**tazzy-tenant**
The tenant the incoming traffic is for.
**Authorization**
The incoming OAuth token. If the API you are producing is on-behalf, this includes details of the logged in principal in the sub field. To access details of the token, your app can call the /helper/parsedOAuthToken endpoint.

````
# produce the API GET /jobs/{job}
# as defined by the developer "tas"

Your endpoint should be mounted at: /tas/devs/tas/jobs/{job}
````

## Consuming a tenant API

Source of Truth (SoT) tenant APIs can be consumed at **<appname>.out.tazzy.io/devs/{dev}{api}**

Your app should attach request headers as below:

**tazzy-secret**
Your app's secret key.
**tazzy-tenant**
The tenant the outgoing API call is for.
**tazzy-saml**
When consuming an on-behalf API, and your app is a web server, pass the same tazzy-saml value that was passed into your app in a request for one of its SSO-protected web pages.

**Authorization**
When consuming an on-behalf API, and your app is an API server, pass the same Authorization value that was passed into your app in a request for one of its on-behalf tenant APIs (i.e. on-behalf chaining).

````
# as the app "jobboard",
# and acting for tenant "acme",  
# call the API GET /jobs/{job}
# as defined by the developer "tas"

curl -H "tazzy-secret: gjKUy7Y7Ehy0KgE32" -H "tazzy-tenant: acme" \
    http://jobboard.out.tazzy.io/devs/tas/jobs/1001
````

## Consuming a tenant API as non-SOT

When an API is produced by multiple apps (as indicated by GET /routes), a specific target app must also be specified - i.e. the API appears at **<appname>.out.tazzy.io/apps/{app}/devs/{dev}{api}**

````
# as the app "jobboard",
# and acting on behalf of tenant "acme",
# call the API GET /jobs/1001
# as defined by the developer "tas"
# and as produced by the app "greenjobs"  

curl -H "tazzy-secret: gjKUy7Y7Ehy0KgE32" -H "tazzy-tenant: acme" \
    http://jobboard.out.tazzy.io/apps/greenjobs/devs/tas/jobs/1001
````

# Security

In iceberg-like fashion, 90% of what TAS does is hidden from the developer, and a very large part of that 90% is to do with security. TAS is designed for today's hostile world where every online system is constantly under attack, and even other apps within TAS must be treated as potentially malicious.

At the API level, your app must declare explicitly each RESTful API that it consumes or produces. TAS uses this information to give tenants absolute insight into what your app is able to do, just like the apps permission list you see when installing a native app on your phone.

[[https://github.com/talentappstore/tas-core-apis/blob/master/docs/images/appinout.png]]

Any tenant installing your app can be confident that its physically impossible for your app to call any other APIs (like **DELETE /candidates** for example).

At the network level, all API calls in or out of your app are protected by HMAC or OAuth, though your app's code is entirely shielded from this by the proxy.

At the identity level, TAS abstracts industry standard SAML authentication so you can protect any part of your app's user interface with single sign on (SSO). If you've engaged in discussions with the IT security folk at your enterprise, you'll know this is just what they are increasingly demanding. The complexities of acting as a SAML service provider are dealt with by the TAS proxy, and entirely hidden from your app.

