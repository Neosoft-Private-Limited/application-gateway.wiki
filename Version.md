While working on an existing application or creating a new one, we may create multiple APIs that may be consumed by many clients. At some point in time we eventually run into the point where a breaking change might be inevitable. Due to this, we may need to provide more functionality in the existing APIs. However, existing API can be consumed by many clients so instead of replacing the existing API we would provide a _new version_ of our API so that consumers of the former model would be still served.

**API versioning** is the process of iterating different versions of your API. Ultimately a part of API design, API versioning often accommodates API consumption changes, structural API shifts, and modifications to the underlying software or program which the API has been built upon.

> Why is API versioning required?

API versioning is required because it ensures _stability and reliability_. If you don't properly version APIs, it can have disastrous effects on _downstream products and services_.

#### API Versioning Ways

It can be done by using the following methods:

* [Header](https://github.com/NeoSOFT-Technologies/application-gateway/wiki/Version#Header)
* [URL or Form parameter](https://github.com/NeoSOFT-Technologies/application-gateway/wiki/Version#URL-or-Form-parameter)
* [First Part of Path](https://github.com/NeoSOFT-Technologies/application-gateway/wiki/Version#First-Part-of-Path)


### Header

Custom Headers are used for providing additional information, troubleshooting and implementing server-side logic, etc. We will send the __version information in the custom header__ and check its value and return the response according to its value.

Add version information in request header using the postman in order to test the API Versioning.
(postman img)

### URL or Form parameter

In this type, it _allows you to pass the version of the API as a parameter in the URL_. Here is how the URL may look like.

* https://dev-gateway.neosofttech.com/user?version=1
* https://dev-gateway.neosofttech.com/user?version=2


(postman img)

### First Part of Path

Using the URL path is the most straightforward approach and most commonly used as well. It gives a clean separation between different versions. Versions are explicitly mentioned in the URL of the API endpoints. Here is how it would look like.

* https://dev-gateway.neosofttech.com/v1/user
* https://dev-gateway.neosofttech.com/v2/user


