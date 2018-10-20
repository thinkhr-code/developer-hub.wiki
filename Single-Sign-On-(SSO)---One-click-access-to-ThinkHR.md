# **_Single Sign-on (SSO)_** for the ThinkHR Platform Application (apps.thinkhr.com)

ThinkHR currently uses a proprietary solution to provide access to the ThinkHR platform application.  This proprietary solution requires a shared key and a mapped user field to provide **_authentication_** and **_authorization_** for ThinkHR application resources.
 
Implementation Options:
* Client Site - Utilizes JavaScript to dynamically generate the ThinkHR application link.
* Server Side - Utilizes AES-256 CBC encryption to generate the token for the ThinkHR application link.

As the ThinkHR platform evolves, we will be deprecating our current SSO application offering in favor of **_OpenID Connect (OIDC)_**, the timeline for this transition is under development.


# **_Single Sign-on (SSO)_** for ThinkHR Platform Resources

Access to ThinkHR Platform Resources is available using **_OpenID Connect (OIDC)_**.  Applications may use **_OIDC_** to retrieve company, user and issue entities utilizing the ThinkHR APIs.  Note: entity visibility is determined by the user’s role in the ThinkHR Platform.

***

 
Terms:
* **Advanced Encryption Standard (AES)** - A specification for the encryption of electronic data established by the U.S. National Institute of Standards and Technology (NIST) in 2001.
* **Authentication** - Verifying that someone is indeed who they claim to be.
* **Authorization** - Deciding which resources a certain user should be able to access, and what they should be allowed to do with those resources.
* **Cypher Block Chaining (CBC)** - A block cipher mode of operation where each block of plaintext is XORed with the previous ciphertext block before being encrypted. 
* **Single Sign-On (SSO)** - Allows a user to enter one username and password in order to access multiple applications.

Standards:
* **JSON Web Token (JWT)** - A JSON-based open standard for creating access tokens that assert some number of claims.
* **OAuth2** - An open standard for **authorization** where any third party application (client) can take actions or access resources from a service on behalf of a user, without the user sharing their credentials with the client.
* **OpenID** - An open standard and decentralized **_authentication_** protocol which allows users to be authenticated by co-operating sites (known as relying parties, or RP) using a third-party service.
* **OpenID Connect (OIDC)** - The current version of **_OpenID_** utilizing a simple **_authentication_** layer on top of **_OAuth2_** (**_authorization_**) and supporting a range of clients, including Web-based, mobile, and JavaScript.

