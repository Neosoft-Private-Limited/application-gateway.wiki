### Whitelisted IPs

**Whitelist IPs** is a list of  IP addresses, that allow user access to the application. Simply put, a whitelist contains a list of IPs that are believed not to be _spammy_ or _fraudulent_.

In update API page, there is one section name _Advanced Options_ in which **Whitelist IPs** functionality is implemented.

![White Blacklist1](https://user-images.githubusercontent.com/80381121/171647801-02c7df9e-2f9b-49a3-862b-8f7f4dd5bbca.png)

If we click on _Enable Whitelisted IPs_ toggle button and add valid IP address, it will be shown in a table format as shown below,

![White Blacklist3](https://user-images.githubusercontent.com/80381121/171647897-1f97b4c6-f090-4845-a47c-6f9aa091c8b8.png)

Run the API using the postman in order to test the Whitelisted IPs and right output can be shown as below,

![White Blacklist4](https://user-images.githubusercontent.com/80381121/171647930-d8005d21-50b3-48c9-b6c8-8ebd8ade1d1c.png)



### Blacklisted IPs

**Blacklisted IPs** is a list of  IP addresses, that block user access to the application. Blacklist is the opposite of the _Whitelist_. 

In update API page, there is one section name _Advanced Options_ in which **Blacklisted IPs** functionality is implemented.

![White Blacklist2](https://user-images.githubusercontent.com/80381121/171647849-7e0ea2ba-352b-4fb1-93da-e6337fa1245a.png)

If we click on _Enable Blacklisted IPs_ toggle button and add valid IP address, it will be shown in a table format as shown below,

![White Blacklist5](https://user-images.githubusercontent.com/80381121/171647972-705ed270-0672-4c09-a834-9590e13e27a2.png)

Run the API using the postman in order to test the Blacklisted IPs and it will throw an error stating **access from this IP has been disallowed**, as shown below,

![White Blacklist6](https://user-images.githubusercontent.com/80381121/171648006-ab119ebd-6e08-4b8d-9fb4-3d05e70225af.png)