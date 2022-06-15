### LoadBalance

Application Gateway supports round-robin load-balancing. This means that Application Gateway will rotate requests through a list of target hosts as requests come in.
 
This can be very useful in microservice architectures where clusters of specialized services are launched for high availability.

This is the Round-Robin LoadBalancing component.

![Load](https://user-images.githubusercontent.com/87525401/173761546-ce5bab03-b94c-4500-baa2-9b776338adfa.PNG)

  We can add the Upstream Url here for LoadBalancing.

![AddDisable](https://user-images.githubusercontent.com/87525401/173764267-ab7e0e7b-a42f-4f51-85c1-ad1fc9d29e65.png)

As we can see the add button for adding the Url in the list is disabled we can't add an empty text to the list.

### Weighting
 
The Application Gateway allows you to control the weighting of the upstreams when using load balancing functionality. For example, you can now configure Application Gateway to send 20% of traffic to one upstream, with 80% to another upstream service.