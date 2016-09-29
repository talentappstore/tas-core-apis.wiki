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
