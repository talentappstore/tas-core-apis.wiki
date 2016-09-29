In iceberg-like fashion, 90% of what TAS does is hidden from the developer, and a very large part of that 90% is to do with security. TAS is designed for today's hostile world where every online system is constantly under attack, and even other apps within TAS must be treated as potentially malicious.

At the API level, your app must declare explicitly each RESTful API that it consumes or produces. TAS uses this information to give tenants absolute insight into what your app is able to do, just like the apps permission list you see when installing a native app on your phone.

[[https://github.com/talentappstore/tas-core-apis/blob/master/docs/images/appinout.png]]

Any tenant installing your app can be confident that its physically impossible for your app to call any other APIs (like **DELETE /candidates** for example).

At the network level, all API calls in or out of your app are protected by HMAC or OAuth, though your app's code is entirely shielded from this by the proxy.

At the identity level, TAS abstracts industry standard SAML authentication so you can protect any part of your app's user interface with single sign on (SSO). If you've engaged in discussions with the IT security folk at your enterprise, you'll know this is just what they are increasingly demanding. The complexities of acting as a SAML service provider are dealt with by the TAS proxy, and entirely hidden from your app.