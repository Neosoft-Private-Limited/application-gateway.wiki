While working on an existing application or creating a new one, we may create multiple APIs that may be consumed by many clients. At some point in time we eventually run into the point where a breaking change might be inevitable. Due to this, we may need to provide more functionality in the existing APIs. However, existing API can be consumed by many clients so instead of replacing the existing API we would provide a _new version_ of our API so that consumers of the former model would be still served.

**API versioning** is the process of iterating different versions of your API. Ultimately a part of API design, API versioning often accommodates API consumption changes, structural API shifts, and modifications to the underlying software or program which the API has been built upon.

> Why is API versioning required?

API versioning is required because it ensures _stability and reliability_. If you don't properly version APIs, it can have disastrous effects on _downstream products and services_.


Acceptance criteria to be added


[![Navigate and Create API](https://user-images.githubusercontent.com/92164758/165923472-1dd359f7-e207-4496-ae63-d71c3410d670.jpg)](https://user-images.githubusercontent.com/80381121/175293236-170c8301-1dbf-4cf6-9c04-99e6e98be39a.mp4)


In update API page, there is one section for versioning named **Version**.

![Version1](https://user-images.githubusercontent.com/80381121/171401057-cf3ab893-96b3-48ae-ab04-fe016eca70b2.png)

This page contains two sections named **Version Setting** and **Versions** as shown below,

![Version2](https://user-images.githubusercontent.com/80381121/171401092-73cf1b56-b4b2-46b3-a49b-5b3d8bf1639e.png)

![Version3](https://user-images.githubusercontent.com/80381121/171401108-f1c7ec80-99eb-4e05-b893-bdc4dbf2ccd1.png)

In Version Setting section, we can choose **Version Data Location** for version type and we need to add **Version Identifier Key Name**.

![Version4](https://user-images.githubusercontent.com/80381121/171401128-88006f96-c92b-4b99-a2a7-53b566dfa947.png)

In Versions section, we can add versions with **Override Target Host** and **Expire Date**.

![Version5](https://user-images.githubusercontent.com/80381121/171401137-e1d2f073-359c-44ad-a48e-38d2ee1cca70.png)


#### API Versioning Ways

It can be done by using the following methods:

* [Header](https://github.com/NeoSOFT-Technologies/application-gateway/wiki/Version#Header)
* [URL or Form parameter](https://github.com/NeoSOFT-Technologies/application-gateway/wiki/Version#URL-or-Form-parameter)
* [First Part of Path](https://github.com/NeoSOFT-Technologies/application-gateway/wiki/Version#First-Part-of-Path)


### Header

Custom Headers are used for providing additional information, troubleshooting and implementing server-side logic, etc. We will send the __version information in the custom header__ and check its value and return the response according to its value.

Add version information in request header using the postman in order to test the API Versioning as shown below,

_For version v1,_

![VersionHeaderTest1](https://user-images.githubusercontent.com/80381121/171401171-4bd6b203-b1df-4147-9ff1-eb39d5f5b3b8.png)

_For version v2,_

![VersionHeaderTest2](https://user-images.githubusercontent.com/80381121/171405426-f4378279-4721-489a-9ffa-f32219e25520.png)

### URL or Form parameter

In this type, it _allows you to pass the version of the API as a parameter in the URL_. Here is how the URL may look like.

* https://dev-gateway.neosofttech.com/versionapi/?version=v1
* https://dev-gateway.neosofttech.com/versionapi/?version=v2

Run the API using the postman in order to test the API Versioning as shown below,

_For version v1,_

![VersionURLTest1](https://user-images.githubusercontent.com/80381121/171401261-ddf18277-29b4-4f77-b619-5193bd72403c.png)

_For version v2,_

![VersionURLTest2](https://user-images.githubusercontent.com/80381121/171401281-9136951f-123a-4bea-ad7d-7b4c1c70e372.png)

### First Part of Path

Using the URL path is the most straightforward approach and most commonly used as well. It gives a clean separation between different versions. Versions are explicitly mentioned in the URL of the API endpoints. Here is how it would look like.

* https://dev-gateway.neosofttech.com/versionapi/v1/
* https://dev-gateway.neosofttech.com/versionapi/v2/


Run the API using the postman in order to test the API Versioning as shown below,

_For version v1,_

![VersionPathTest1](https://user-images.githubusercontent.com/80381121/171401196-6a7a1bd8-066f-4784-b7f3-71a6bc45f022.png)

_For version v2,_

![VersionPathTest2](https://user-images.githubusercontent.com/80381121/171401228-b12d60ea-dfeb-4a40-a684-7af7a7d4d146.png)
