> **How to Create API ?**

Open Gateway dropdown and click on APIs, it will take you to API list. Then click on **_Create API_** button.

![CreateApi](https://user-images.githubusercontent.com/80381121/171160436-e44064e9-3f60-4f73-a3c8-8765e766f476.png)

That will redirect you to Create API page,

![CreateApi](https://user-images.githubusercontent.com/80381121/171158474-42998730-07a0-4dc7-94ab-eb82c634e062.png)

This page contains following fields;

### API Name


### Listen Path

Listen path is part of URL which should be called to order make request to a particular API

It is one of the most essential part of API definition in Application Gateway as it acts like a entry point to access API

![ListenPathValidation](https://user-images.githubusercontent.com/80381121/171159232-2eb847ac-3d05-456b-9a51-e847e19772f7.png)

![Listen Path](https://user-images.githubusercontent.com/92164758/165931520-f6c58852-ffad-4efb-9443-2c5ce58d4dde.png)


### This is how it should be used while making a request

![Listen Path in URL pane](https://user-images.githubusercontent.com/92164758/165929420-c8858cb5-212b-495f-aabd-6e0fdbe5abd9.jpg)

### Target URL

Target URL is endpoint which your API should hit after getting a request

If all condition satisfies in Application Gateway for API endpoint then Application Gateway will make a call to target URL and return the response from it.

It is also one of the most important part of API definition in Application Gateway as obviously end target should be known to make a request.


![target url](https://user-images.githubusercontent.com/92164758/165933896-aec37426-f606-4e75-8d31-219bf68c2611.png)

### API Status

As when we use this API it would be in Active state
We can toggle this status from Active to InActive or Vice Versa

![api status](https://user-images.githubusercontent.com/92164758/165936051-14ffa0d3-21f7-45b4-854c-151abca4abfe.png)

It can be useful in scenarios where one had configured an API and wants to temporarily stop this API from being used instead of deleting it.
Activating that API would be as easy as just toggling a switch.


Fill all the details and click on Save button on top right corner.

![CreateApiFilled](https://user-images.githubusercontent.com/80381121/171162951-3d38aed0-171c-4794-a790-0b9964c7c085.PNG)