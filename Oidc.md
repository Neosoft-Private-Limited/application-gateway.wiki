**OpenID Connect (OIDC)** is an authentication protocol  that verifies a user's identity when a user tries to access a protected _Hypertext Transfer Protocol Secure (HTTPS)_ endpoint based on the **OAuth2** protocol. OIDC uses the standardized message flows from OAuth2 to provide identity services. _OAuth_ is an open standard for authorization, compared to OIDC which is an open standard for authentication.


> **How does OpenID Connect work?**

img

* OIDC is based on OAuth and simply extends its capabilities. OAuth was originally designed to enable delegated access, allowing a user to sign into one application and receive access to another application.
* The application starts with an OAuth flow that asks the user to authorize a request. As part of that flow, the client will include the OpenID Connect scope along with scopes for any additional information it wants about the user.
* After the request is processed, the client will receive an **access token** as well as an **ID token** issued by the authorization server that contains claims that carry information about the user.
* The user’s SSO (single sign-on) experience is made possible by the delivery of the ID token from the authorization server to the client. The client can then contact a special endpoint on the authorization server known as the User-Information endpoint to receive the remaining claims about the user.

#### ID Tokens
OIDC introduces authentication to OAuth by including additional components, such as an ID token, which is issued as a **JSON Web Token (JWT)**. It  includes _identifiable information about the user_, such as their _name and email address_. The application can use this ID Token to prove users are authenticated.

The _access token is not the same as an ID token_ because it does not contain any identifiable information on the user. 
An ID token is evidence of authentication; an access token is not. This is because ID tokens can only be obtained when the user explicitly gives a client access to whatever information it requests and requires.

Access tokens exist to authorize access to resources, such as applications and servers, on a limited basis.


In update API page, in Settings tab, there is one section name Authentication in which you can choose OIDC and it will look like below,

img

We can add Issuer, clientID and policy for selected API and table will be added as shown below,

img

#### Validations
We have implemented some validations for this section.

1. Issuer field has URL validation.
1. We cannot add duplicate Issuers.
1. We cannot add duplicate ClientIDs with same policy.
1. If there is no policy for selected API, it will show No policy available.
