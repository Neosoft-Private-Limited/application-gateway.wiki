> **How to Create API ?**

Acceptance criteria to be added


[![Navigate and Create API](https://user-images.githubusercontent.com/92164758/165923472-1dd359f7-e207-4496-ae63-d71c3410d670.jpg)](https://user-images.githubusercontent.com/80381121/174956851-fa52d8a8-d78e-4b8f-97aa-6428df04be6c.mp4)


Open Gateway dropdown and click on APIs, it will take you to API list. Then click on **_Create API_** button.

![CreateApi](https://user-images.githubusercontent.com/80381121/171160436-e44064e9-3f60-4f73-a3c8-8765e766f476.png)

That will redirect you to Create API page,

![CreateApi](https://user-images.githubusercontent.com/80381121/171158474-42998730-07a0-4dc7-94ab-eb82c634e062.png)

**This page contains following fields,**

### API Name

Every API should be assigned API name.

### Listen Path

Listen path is part of URL which should be called in order to make request to a particular API. It is one of the most essential part of API definition in Application Gateway as it acts like a entry point to access API.

_We also have validation for Listen path. It should start and end with the "/"._

![ListenPathValidation](https://user-images.githubusercontent.com/80381121/171159232-2eb847ac-3d05-456b-9a51-e847e19772f7.png)


### Target URL

Target URL is endpoint which your API should hit after getting a request. If all condition satisfies in Application Gateway for API endpoint then Application Gateway will make a call to target URL and return the response from it.

It is also one of the most important part of API definition in Application Gateway as obviously end target should be known to make a request.

### API Status

To use an API it would be in Active state. We can toggle this status from Active to InActive or Vice Versa.

It can be useful in scenarios where one had configured an API and wants to temporarily stop that API from being used instead of deleting it. Activating that API would be as easy as just toggling a switch.


**Now, fill all the details and click on Save button on top right corner.**


![CreateApiFilled](https://user-images.githubusercontent.com/80381121/171162951-3d38aed0-171c-4794-a790-0b9964c7c085.PNG)

After saving the data, it will redirect to update api page.

You can check the API list page, it will now have new created API in the list.

![ApiList](https://user-images.githubusercontent.com/80381121/171159200-3f8f7214-f8ae-4cbc-abec-93018713b5d0.png)