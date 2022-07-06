**OpenID Connect (OIDC)** is an authentication protocol  that verifies a user's identity when a user tries to access a protected _Hypertext Transfer Protocol Secure (HTTPS)_ endpoint based on the **OAuth2** protocol. OIDC uses the standardized message flows from OAuth2 to provide identity services. _OAuth_ is an open standard for authorization, compared to OIDC which is an open standard for authentication.


> **How does OpenID Connect work?**

![OidcWorkflow](https://user-images.githubusercontent.com/80381121/172095993-5bb971aa-47f3-41fa-ba06-fe186172ce2d.png)

* OIDC is based on OAuth and simply extends its capabilities. OAuth was originally designed to enable delegated access, allowing a user to sign into one application and receive access to another application.
* The application starts with an OAuth flow that asks the user to authorize a request. As part of that flow, the client will include the OpenID Connect scope along with scopes for any additional information it wants about the user.
* After the request is processed, the client will receive an **access token** as well as an **ID token** issued by the authorization server that contains claims that carry information about the user.
* The user’s SSO (single sign-on) experience is made possible by the delivery of the ID token from the authorization server to the client. The client can then contact a special endpoint on the authorization server known as the User-Information endpoint to receive the remaining claims about the user.

#### ID Tokens
OIDC introduces authentication to OAuth by including additional components, such as an ID token, which is issued as a **JSON Web Token (JWT)**. It  includes _identifiable information about the user_, such as their _name and email address_. The application can use this ID Token to prove users are authenticated.

The _access token is not the same as an ID token_ because it does not contain any identifiable information on the user. 
An ID token is evidence of authentication; an access token is not. This is because ID tokens can only be obtained when the user explicitly gives a client access to whatever information it requests and requires.

Access tokens exist to authorize access to resources, such as applications and servers, on a limited basis.

[![OIDC Demo](https://user-images.githubusercontent.com/80379995/177539731-ec96dc4b-ebfc-4991-b515-44910ce84e43.png)](https://user-images.githubusercontent.com/80379995/177537678-b98f7d3e-b575-4589-a273-3acab262c82c.mp4)

In update API page, in Settings tab, there is one section name Authentication in which you can choose OIDC and it will look like below,

![Oidc1](https://user-images.githubusercontent.com/80381121/172096020-616cd8fe-6542-42be-8ae1-1fd4f971fcb9.png)

We can add Issuer, clientID and policy for selected API and table will be added as shown below,

![Oidc2](https://user-images.githubusercontent.com/80381121/172096022-c8539a50-6c47-4a26-b153-7aab8de83ce2.png)

#### Validations
We have implemented some validations for this section.

**1. Issuer field has URL validation.**

![Oidc3](https://user-images.githubusercontent.com/80381121/172096023-11211d45-dba9-402c-909e-db1ad11700b0.png)

**2. We cannot add duplicate Issuers.**

![Oidc4](https://user-images.githubusercontent.com/80381121/172096025-ee95db38-8e57-4495-ba36-334ff072490d.png)

**3. We cannot add duplicate ClientIDs with same policy.**

![Oidc5](https://user-images.githubusercontent.com/80381121/172096026-fc29f8bc-497f-4935-a05f-7a454d7c5134.png)

**4. If there is no policy for selected API, it will show No policy available.**

![Oidc6](https://user-images.githubusercontent.com/80381121/172096017-5557d1db-2b0b-460a-ad0f-9a75e9de51b7.png)