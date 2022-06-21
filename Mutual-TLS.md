## Mutual TLS

Mutual TLS is a common security practice that uses client TLS certificates to provide an additional layer of protection, allowing cryptographically verifying the client information.

In most cases when you try to access a secured HTTPS/TLS endpoint, you experience only the client-side check of the server certificate. The purpose of this check is to ensure that no fraud is involved and the data transfer between the client and server is encrypted. 

In fact, the TLS standard allows specifying the client certificate as well, so the server can accept connections only for clients with certificates registered with the server certificate authority, or provide additional security checks based on the information stored in the client certificate.
This is what we call “Mutual TLS” - when both sides of the connection verify certificates.

In Application Gateway, you can enable MTLS by going to the update API page, in the Settings tab, there is one section name Authentication in which you can click on the toggle _Enable Mutual TLS_.

![mtls](https://user-images.githubusercontent.com/87525401/174809759-a8b88e60-ae3f-4a5e-af2c-afef3669ffe9.PNG)

You can add the certificate by clicking on the Add Certificate.

![mtlsnew](https://user-images.githubusercontent.com/87525401/174810783-c4ff3445-fd89-4bb9-b336-ce70815072e0.PNG)

Upload the certificate from here.

![add](https://user-images.githubusercontent.com/87525401/174816099-9c372b9c-9cfc-4848-8e2d-48d9f4c5c7b9.PNG)

After uploading the certificate, you can see the certificate Id on the left-hand-side table.

![table](https://user-images.githubusercontent.com/87525401/174812237-8edd309f-7f11-4fd1-86b9-8edf0660b745.PNG)

It only except a .pem type certificate.

![pemerror](https://user-images.githubusercontent.com/87525401/174818426-ca14bc62-beaa-4169-b836-cc9cf5a69270.PNG)

You can't add the same certificate again. It will show the error.

![errorALready](https://user-images.githubusercontent.com/87525401/174817354-6295fd27-1793-4f82-96ab-d5347ef75f25.PNG)

By clicking on the **'+'** button the certificate gets added to the right-hand-side table and you can add that certificate to your API.

![righttable](https://user-images.githubusercontent.com/87525401/174813048-b48dca3d-c30f-4524-816b-15d1af59cf81.PNG)

You can also add the certificate to the API, which you have already uploaded by adding the Id in the certificate ID section.

![newcer](https://user-images.githubusercontent.com/87525401/174820097-5131630f-ee9e-43a5-9904-c25aaa8df2c5.PNG)

You can not add the same certificate again. It will show the error.

![selected](https://user-images.githubusercontent.com/87525401/174814013-11f04141-2d8f-4504-a022-20741a955583.PNG)

****You can also remove the certificate from your API by clicking on the _"-"_ button on the right-hand-side table.****

