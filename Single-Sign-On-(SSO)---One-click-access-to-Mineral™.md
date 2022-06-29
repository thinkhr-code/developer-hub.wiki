![SSO Options](https://user-images.githubusercontent.com/103222637/176558236-0f40dd0e-24de-4e44-9e67-79769415774a.png)

# **_[Single Sign-on (SSO)][Appendix]_** for the Mineral&trade; Platform Application (apps.trustmineral.com)

Mineral&trade; currently uses a proprietary solution to provide access to the Mineral&trade; platform application.  This proprietary solution requires a shared key and a mapped user field to provide **_[authentication][Appendix]_** and **_[authorization][Appendix]_** for Mineral&trade; application resources.
 
Implementation Options:

* Client Site - Utilizes JavaScript to dynamically generate the Mineral&trade; application link.
* Server Side - Utilizes AES-256 CBC encryption to generate the token for the Mineral&trade; application link.

As the Mineral&trade; platform evolves, we will be deprecating our current application SSO offering in favor of **_[OpenID Connect (OIDC)][Appendix]_**, the timeline for this transition is under development.

## Samples

Both Server-side and Client-side implementation samples are available [here][SSO Samples].  If you need assistance or would like to see samples in another language, please let your account manager know or email us at [Developer Support][Developer Support]


# <br/>**_[Single Sign-on (SSO)][Appendix]_** using **_[OpenID Connect (OIDC)][Appendix]_**

Client applications may use **_[OIDC][Appendix]_** to retrieve entities (e.g. company, user, issue, alert) via the Mineral&trade; Platform APIs or to provide seamless access to Mineral&trade;'s web application.  Note: entity and feature visibility are determined by **_[Role-Based Access Control (RBAC)][Appendix]_** and may be modified only by changing a user's role assignment.

## Samples

Implementation samples are available [here][OIDC Samples].  If you need assistance or would like to see samples in another language, please let your account manager know or email us at [Developer Support][Developer Support]

Sample API calls are also part of our [Postman Collection][Postman Collection]


## **_[SSO][Appendix]_** using OIDC is available on the Mineral&trade; platform for the following use cases:

### Option 1 : Utilize **_[SSO][Appendix]_** to access the Mineral&trade; Platform, Mineral&trade; acts as the **_[IDP][Appendix]_** - 2-legged Implicit

1. Client accesses the Mineral&trade; Identity Token API using their client credentials, a grantType of 'sso' and the mappedValue of the user they wish to sign-on as. (Samples showing this transaction are available both within
the Postman Collection and the samples/oidc directory.)
2. Once the credentials and user information are validated an access token, refresh token, and sso_url will be returned.  
3. The access token may now be submitted in the Authorization Header as a Bearer Token for all Mineral&trade; Platform APIs.  Data requests are restricted based on the user's permissions and roles.  The refresh token may be used to acquire a new access token once the current one has expired.
4. The sso_url may now be used to forward the user to our web application.  Just redirect the user to the provided URI and they will be deposited into the Mineral&trade; web application.

### Option 2 : Utilize **_[SSO][Appendix]_** to access the Mineral&trade; Platform APIs, a Third-Party (e.g., Google) acts as the **_[IDP][Appendix]_** - 3-legged Standard

1. Client application logs in to the IDP and receives and identity token and access token.
2. Client accesses the Mineral&trade; Identity Token API using their client credentials, a grantType of 'openid', the identity token and the access token.
3. Once the credentials and user information are validated an access token, refresh token and redirect URI will be returned.  
4. The access token may now be submitted in the Authorization Header as a Bearer Token for all Mineral&trade; Platform APIs.  Data requests are restricted based on the user's permissions and roles.


### Option 3 : Utilize **_[SSO][Appendix]_** to access the Mineral&trade; Platform web application, a Third-Party (e.g., Google) acts as the **_[IDP][Appendix]_** - 3-legged Standard

1. Client application logs in to the IDP and receives and identity token and access token.
2. Client accesses the Mineral&trade; Identity Token API using their client credentials, Mineral&trade; partner Id, a grantType of 'openid', the identity token and the access token.
3. Once the credentials and user information are validated an access token, refresh token and redirect URI will be returned.  
4. The redirect URI may now be used in conjunction with the partner id and the desired destination URI (if any) to complete the transaction and deposit the user into the Mineral&trade; web application.


## Setup

To get started with OIDC the following steps much be completed by the Client and their Mineral&trade; Account Team:

1. Client indicates which User field they will use for **_[Single Sign-On (SSO)][Appendix]_** - email or username.
2. Mineral&trade; Production and Sandbox accounts are created and credentials (i.e. partner id, clientId & clientSecret) for each environment are provided to the client.
3. If an **_[OIDC][Appendix]_** **_[Identity Provider (IDP)][Appendix]_** is being used then the client must provide the following information to Mineral&trade; for each environment:

   a. Issuer (e.g. accounts.google.com)<br/>
   b. Identity Token Validation URL (e.g. https://www.googleapis.com/oauth2/v3/certs)<br/>
   c. User Information URL (e.g. https://www.googleapis.com/oauth2/v3/userinfo)<br/>


## Request Support for a new **_[IDP][Appendix]_**

Mineral&trade; requires Clients to provide the following information to register a new **_[IDP][Appendix]_** with the Mineral&trade; Platform:

1. An Application Registration Interface: An interface for client application (e.g. Mineral&trade;) registration. Usually this results in generation of a unique pair of appId and appSecret. This interface is also used for other parameters like setting up a redirect URL.
2. Authorization Endpoint: An API that will accept a client authorization request and redirect to the **_[IDP][Appendix]_**'s login page. 
3. Token Endpoint: An API provides a JWT based identity token and access token for the authenticated user.
4. Issuer: The JWT tokens contain attributes called claims. Issuer is one of the claims that helps the client application (e.g. Mineral&trade;) in ensuring that token is coming from an authorized issuer.
5. Token Validation Endpoint: An API to validate signature of identity token using valid certificates. 
6. User Info Endpoint: An API to retrieve authenticated user's details such as email, phone etc. This information is retrieved using the access token provided in step 3.
7. Documentation: Detailed **_[IDP][Appendix]_** documentation on usage of all of the above points.

Once Mineral&trade; receives this information it will be added to the specified environment and validated.  upon successful validation the Client will be notified that their **_[IDP][Appendix]_** is now operational and available for use with that environment.

 
[Appendix]: Appendix---Common-Terms-and-Standards.md
[SSO Samples]: https://github.com/thinkhr-code/developer-hub/tree/master/samples/sso
[OIDC Samples]: https://github.com/thinkhr-code/developer-hub/tree/master/samples/openid_connect
[Postman Collection]: https://github.com/thinkhr-code/developer-hub/tree/master/postman
[Developer Support]: mailto:developersupport@trustmineral.com
