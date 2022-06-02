**Cross-Origin Resource Sharing (CORS)** is an HTTP-header based mechanism that allows a server to indicate any _origins_ (domain, scheme, or port) other than its own from which a browser should permit loading resources.

It is a W3C standard that allows a server to make _cross-domain calls from the specified domains_, while rejecting others by default due to browser security it prevents a web page from making one domain Ajax request to another domain.

In update API page, there is one section name _Advanced Options_ in which **CORS Options** functionality is implemented.

![Cors1](https://user-images.githubusercontent.com/80381121/171618592-5388327a-4e9d-4ec7-9c97-e731afa1a267.png)

* **Allow credentials:** Indicates whether or not the response to the request can be exposed when the credentials flag is true.
* **Max credentials age:** Indicates how long the results of a preflight request can be cached.
* **Allowed origins:** Indicates whether the response can be shared.
* **Allowed methods:** Specifies the method or methods allowed when accessing the resource in response to a preflight request.
* **Allowed headers:** Used in response to a preflight request to indicate which HTTP headers can be used when making the actual request.
* **Exposed headers:** Indicates which headers can be exposed as part of the response by listing their names.
* **Origin:** Indicates where a fetch originates from.


**NOTE:** 
* _We also have validation for each input field. No duplicate value should be added._
* _Allowed origins field has URL validation._

_Validation for Allowed Origins,_

![Cors2](https://user-images.githubusercontent.com/80381121/171623390-a167956e-55cd-4067-84ef-4838fae4f5eb.png)

_Validation for duplicate Allowed Origins,_

![Cors3](https://user-images.githubusercontent.com/80381121/171623415-3ee5202c-7a29-42a2-99b0-663597b42378.png)


_Validation for duplicate Allowed Methods,_

![Cors4](https://user-images.githubusercontent.com/80381121/171623434-9e7e86dc-ee3f-42e0-8fcb-480ca817b596.png)

