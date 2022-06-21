**Authentication** is the process of validating user credentials. A simple example of authentication is entering a username and password when you log in to any website. These credentials are verified from the database or any other alternative, if it exists then the user is a valid candidate for the next Process-Authorization.

It is basically a process where the application, system or device makes sure that the user trying to gain access is really the person allowed to do so. The main purpose of doing so is preventing any kind of illegal or unauthorized access. 

We have implemented following authentication types in our application,

* [Open(Keyless)](https://github.com/NeoSOFT-Technologies/application-gateway/wiki/Authentication#Open(Keyless))
* [Authentication Token](https://github.com/NeoSOFT-Technologies/application-gateway/wiki/Authentication#Authentication-Token)
* [OIDC(Open ID Connect)](https://github.com/NeoSOFT-Technologies/application-gateway/wiki/Oidc)
* [Mutual TLS](https://github.com/NeoSOFT-Technologies/application-gateway/wiki/Mutual-TLS)


### Open(Keyless)

Open (Keyless) authentication provides authentication without performing any type of client verification. Keyless access represents completely open access for API and causes application to bypass any session-based middleware.


Open access is very useful for situations where analytics is the key reason for tracking usage, using the node as a reverse logging proxy, since it adds extremely low latency to proxied requests. It can offer a great way to monitor how an API is being used by existing users without having to use a key store.

_Keyless access will allow all requests through. All access control, versioning, quotas, and rate limiting will not be possible as individual sessions are not identified._

![OpenKey](https://user-images.githubusercontent.com/87525401/174791033-7b647051-ddd0-47e5-ba0e-a516ff098291.PNG)



### Authentication Token

Application Gateway provides authentication token access as one of the most convenient building blocks for managing the security of your API. 
Authentication tokens are added to a request as a header or as a query parameter.

These tokens are used as part of the _Authorization_ header.

![Authentication1](https://user-images.githubusercontent.com/87525401/174790647-a7b34924-d3e3-4e84-a204-4638a6f28008.PNG)