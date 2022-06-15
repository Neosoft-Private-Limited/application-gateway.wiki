### LoadBalance

Application Gateway supports round-robin load-balancing. This means that Application Gateway will rotate requests through a list of target hosts as requests come in.
 
This can be very useful in microservice architectures where clusters of specialized services are launched for high availability.

This is the Round-Robin LoadBalancing component.

![Load](https://user-images.githubusercontent.com/87525401/173761546-ce5bab03-b94c-4500-baa2-9b776338adfa.PNG)

 Here we can add the Upstream Url for LoadBalancing.

![AddDisable](https://user-images.githubusercontent.com/87525401/173764678-35788a2b-5ddf-43b5-8e06-6140e8ec2159.png)

As we can see the add button for adding the Url in the list is disabled we can't add an empty text to the list.

  _We also have validation for Url._ 

![ValidationUrl](https://user-images.githubusercontent.com/87525401/173765869-a0ce08ca-a080-4558-8a7e-4fa2fb9047db.PNG)

**For adding the upstream URL. Write the upstream target URL in the text field and click on the add button.**

![addUrl](https://user-images.githubusercontent.com/87525401/173768234-5cab45d8-a99a-4118-930b-695877a7445e.PNG)

 The URL is added to the table below after clicking on the add button.

![loadurl](https://user-images.githubusercontent.com/87525401/173767317-40e3657c-0aca-4df3-a3b4-e77bc27a11f3.PNG)



### Weighting
 
The Application Gateway allows you to control the weighting of the upstreams when using load balancing functionality. For example, you can now configure Application Gateway to send 20% of traffic to one upstream, with 80% to another upstream service.