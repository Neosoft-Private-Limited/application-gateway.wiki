### LoadBalance

Application Gateway supports round-robin load-balancing. This means that Application Gateway will rotate requests through a list of target hosts as requests come in.
 
This can be very useful in microservice architectures where clusters of specialized services are launched for high availability.

[![Navigate and Create API](https://user-images.githubusercontent.com/92164758/165923472-1dd359f7-e207-4496-ae63-d71c3410d670.jpg)](https://user-images.githubusercontent.com/87525401/175003114-d19fcce0-579f-49dc-8cf6-85bfff990a67.mp4)

This is the Round-Robin LoadBalancing component.

![Load](https://user-images.githubusercontent.com/87525401/173761546-ce5bab03-b94c-4500-baa2-9b776338adfa.PNG)

 Here you can add the Upstream Url for LoadBalancing.

![AddDisable](https://user-images.githubusercontent.com/87525401/173764678-35788a2b-5ddf-43b5-8e06-6140e8ec2159.png)

As you can see the add button for adding the Url in the table is disabled. You can't add an empty text to the table.

  _We also have validation for Url._ 

![ValidationUrl](https://user-images.githubusercontent.com/87525401/173765869-a0ce08ca-a080-4558-8a7e-4fa2fb9047db.PNG)

**For adding the upstream URL. Write the upstream target URL in the text field and click on the add button.**

![addUrl](https://user-images.githubusercontent.com/87525401/173768234-5cab45d8-a99a-4118-930b-695877a7445e.PNG)

 The URL is added to the table below after clicking on the add button.

![loadurl](https://user-images.githubusercontent.com/87525401/173767317-40e3657c-0aca-4df3-a3b4-e77bc27a11f3.PNG)

 You can't add the same URL again to the table. If you try to add so it will show the error.

![ErrorAddUrl](https://user-images.githubusercontent.com/87525401/174005027-b78b3fc1-0698-4968-b75b-f54c4978816d.PNG)

**You can delete the added URL from the table by clicking on the delete icon.**
![deleteicon](https://user-images.githubusercontent.com/87525401/173772915-f33dba6b-8a1f-4eb0-bb8b-4eb084c02c84.PNG) 




### Weighting
 
The Application Gateway allows you to control the weighting of the upstreams when using load balancing functionality. For example, you can now configure Application Gateway to send 20% of traffic to one upstream, with 80% to another upstream service.

![weighting2](https://user-images.githubusercontent.com/87525401/174012828-faad8457-a905-47c1-a193-b10b9a46c5d1.PNG)

