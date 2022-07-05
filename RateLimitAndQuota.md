## Rate Limit

Rate limiting is one of the fundamental aspects of managing traffic to your APIs. Rate limiting can easily become one of the easiest and most efficient ways to control traffic to your APIs. Rate limit may be used as an extra line of defence around the attempted denial of service attacks.

[![Navigate and Create API](https://user-images.githubusercontent.com/92164758/165923472-1dd359f7-e207-4496-ae63-d71c3410d670.jpg)](https://user-images.githubusercontent.com/87525401/177274775-6020cdd5-8649-423b-8790-3e708a8a0fcc.mp4)

![RateLimit](https://user-images.githubusercontent.com/87525401/174574032-40ce82fd-b5bc-48cc-9563-b31f01a78679.PNG)

**How Rate Limit works**

Rate limits are calculated in Requests Per Second (RPS). For example, let’s say you only want to allow a user to call the API a maximum of 10 times per minute. In this case, you would apply a rate limit to their API expressed as “10 requests per 60 seconds”. 

![RateLimit1](https://user-images.githubusercontent.com/87525401/174574440-686b1e8c-294e-4d16-84e7-6a529536bc43.PNG)

This means that the user will be able to successfully call the API up to 10 times within any 60 second interval and after that, the user will get an error stating their rate limit has been exceeded if they call it an 11th time within that time frame.


![errorRate](https://user-images.githubusercontent.com/87525401/174730427-2fcfb850-00d2-43c4-8db8-07656439aed5.PNG)

You can also disable the Rate Limit. This means the user can send an unlimited request to the API.

If you disable the rate limit on **Api-level**, the rate limit applied in the key and policy level will not work.

![disablerate](https://user-images.githubusercontent.com/87525401/174578341-ec53f87f-f896-4f73-9b93-df572dba4a4f.PNG)

_We also have validation for RateLimit._

![ValidationRate](https://user-images.githubusercontent.com/87525401/174579389-147bc136-1e20-48ce-8d2a-638cd30edf7d.PNG)

## Quotas

A quota is similar to a rate limit, as it allows a certain number of requests through in a time period. However, traditionally these periods are much longer.

For example, if you would like to have a user only have 10,000 requests to the API per month, you can create a key that has no rate limiting but will disallow access once the quota is empty. Application Gateway will automatically reset the quota if the time limit on reset has been exceeded.

You can also disable the Quota. This means the user can send an unlimited request to the API.

If you disable the Quota on **Api-level**, the Quota applied in the key and policy level will not work.

![quota](https://user-images.githubusercontent.com/87525401/174582860-c72c42ec-0ab5-47ba-b06f-d9f77f99b82f.PNG)



