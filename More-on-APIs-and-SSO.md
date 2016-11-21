[Tenant APIs](#tenant-apis)
--------
- [Source of truth](#source-of-truth)
- [Non-source of truth](#non-source-of-truth)
- [Mixed SoT and non-SoT](#mixed-sot-and-non-sot)
- [On-behalf Tenant APIs](#on-behalf-tenant-apis)


[Core APIs](#core-apis)
---
- [Core-out APIs](#core-out-apis)
- [Core-in APIs](#core-in-apis)

SSO
---
- [SSO and principal types](#sso-and-principal-types)



## Tenant APIs

The APIs (like GET /jobs) that apps consume and produce on each other are called tenant APIs (as distinct from the core APIs between an app and the TAS core).

TAS is an open platform, and there is no single, definitive, sanctioned set of tenant APIs. Any developer can register tenant APIs, and any app can produce or consume any tenant APIs, regardless of who has registered them. (Of course using existing, popular APIs rather than defining your own will make your app more widely useful).

In www.talentappstore.com, any tenant API that you register must be provided under an open source license, so that other developers can freely use your API in their apps without legal encumberance.

To register an API you specify:

* URI template, e.g. /openings

* supported http methods, e.g. POST, HEAD, GET, DELETE, etc.

* whether the API is on-behalf or not


## Source of truth

When your app produces or consumes any tenant API, it does so either as "source of truth" (SoT), or not (non-SoT).

**Note:** APIs themselves are not defined as source of truth - only the way they are produced or consumed is. 
 
Producing an API as source of truth means that your app is acting as the definitive source (i.e., the master record) for that API.

There are many natural sources of truth in HR apps, e.g. for job openings, candidates, job applications, job board postings, onboardings events, employee referrals, etc.

Since there can be only one master record, a tenant can only install one app that acts as source of truth for a given API.

For example, an app like an applicant tracking system would probably produce the tenant API **GET /candidates** as source of truth, since it holds the master table for all of the tenant's candidates.

It is usually easier for other apps to consume SoT APIs. For example any app that wants a list of all candidates simply consumes **GET /candidates** - it does not need to know which app actually produces the API, or deal with somehow merging multiple sets of candidates, dealing with duplicates, etc.


## Non-source of truth

APIs can also be produced and consumed as non-source of truth (non-SoT).

A tenant can install multiple apps that produce a given API, as long as they all do so as non-SoT.

For example, the tenant API **POST /jobs/{job}/deltaPings** can be produced by any app that wants to be alerted about changes to the tenant's jobs. This could include many apps - e.g. a job board app, a job alerts email app, a mobile push app that sends new jobs to a candidate's smart watch, etc.

Each of those apps would produce **POST /jobs/{job}/deltaPings** as non-SoT. This allows them all to coexist at a single tenant.


## Mixed SoT and non-SoT

Often it makes sense for a tenant to install one app that produces an API as SoT, and multiple apps that produce the same API as non-SoT.

For example, a tenant may install:

* an ATS app that produces **GET /categories** as SoT (since the tenant has a single set of job skills that apply to their business, like IT, Finance, Marketing, etc.)

* a number of job board apps that produce **GET /categories** as non-SoT (since each job board has its own distinct set of skills, unique to that board rather than to any single tenant)

A tenant might then install a mapper app that would maintain mappings between the tenant's categories, and the categories of each job board the tenant posts their jobs to. The mapper app would consume the **GET /categories** API as SoT and as non-SoT.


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



## Core APIs

Core APIs are between the TAS core and an app. They are fixed, relatively few in number and defined by TAS itself, and used primarily for housekeeping.

Core APIs are the only type of API call that we bill you for. There is no charge for API calls between apps, i.e. tenant APIs. However to make a tenant API call, under the covers the proxy may need to make a core API call on your app's behalf to fetch an OAuth token, so you may still incur a charge.

There are two types of core APIs - core-in and core-out.

## Core-out APIs

Core-out APIs are where the TAS core calls an API on an app. For example, whenever a new tenant installs your app, the TAS core calls the core-out API call **POST /tenants/{tenant}** on your app, to alert it that it has a new customer. Your app might respond by inserting a row into its internal customers table.

Likewise when a tenant uninstalls your app, your app will receive the core-out API call **DELETE /tenants/{tenant}**. Your app might delete from the customers table, destroy a docker container hosting the tenant's non-multitenant software, etc.

The core-out APIs are detailed at [http://talentappstore.github.io/tas-core-apis/generated/coreOut.raml.html](http://talentappstore.github.io/tas-core-apis/generated/coreOut.raml.html).

## Core-in APIs

Core-in APIs are where an app makes an API call against the TAS core.

For example, an app might call **GET /tenants/{tenant}** to fetch the tenant's logo.

The core-in APIs are listed at [http://talentappstore.github.io/tas-core-apis/generated/coreIn.raml.html](http://talentappstore.github.io/tas-core-apis/generated/coreIn.raml.html).


## SSO and principal types

If you're familiar with identity concepts and single sign on, you'll know that SSO platforms typically require that users, before they can use an app (i.e. a service provider or SP), must first authenticate via an identity provider (IdP) such as Active Directory.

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

