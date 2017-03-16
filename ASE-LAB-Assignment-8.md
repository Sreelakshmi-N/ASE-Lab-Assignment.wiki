### Name: Sreelakshmi Nandanamudi

### Class ID: 60

### Question:

Extend your application created in Lab tutorial 7 with the following:

* Use at least one Cordova plugin related to your project

* Use Yslow to analyse the performance of all your htmls.

* Deploy your application to your android device

### Cordova plugin and Mashup Application

### Description

I have created an application using my previous ionic mashup Application (Mashup of Google Knowledge Graph API and text to speech API). In this application, I used Cordova geolocation API to track down the coordinates of your current location and display them accordingly.

The flow of the application is as follows. Firstly, the pages used in the application are as follows:

Index page
Mashup page
Location page
Login page
Register page

### _Index page:_

In index page, the login page shows up first and if the user is already an existing user, then the user can log into the application and get redirected to mashup and location page. If not, then the user can register and log into the application using the correct credentials and if the credentials are correct then authentication is done and gets redirected to location page.

### _Mashup page:_

In mashup page, the mashup page is the combination of google knowledge graph API and google text to speech API. What happens is that, we enter a query into the search bar and then using google knowledge graph search API, description about the query is returned and that description is read using google text to speech API. This is how the Mashup page works.

### _Location page:_

In Location page, we used Cordova geolocation plugin, which returns the coordinates of your current location in latitude and longitude. From location page, the user can be redirected to mashup page and if the user wishes they can log out. This is about Location page.

### _Login page:_

In the login page, we have mainly two fields they are Username and Password and on adding the correct credentials, the user can log into the application and get redirected to the mashup and location page to get coordinates about the current location and description about the current location.

### _Register page:_

In register page, we have mainly three fields, they are Username, Password, and Confirm Password and basing on your details validations are cross checked and if everything is okay then these credentials are saved and the user can log in using these credentials.

### _Flow of the Application:_

The flow of the application is as follows, firstly a new user or an existing user logs into the application accordingly and then after he logs into the application, the user gets redirected to location page, where current location coordinates are obtained and hence then by using mashup page we can know what's around these coordinates as google knowledge graph gives detailed description and text to speech API reads out the description. This is the general flow of my application.

### _Screenshots_

### _Web Application_

This is ionic mashup web application login page!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/login.png)

If the correct credentials are not given then login authentication will fail!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/loginfail.png)

If user is already a new user then, user registers and logs into the application!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/register.PNG)

This is the homepage, where the location page is present and current location coordinates are obtained!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/home1.png)

In the homepage, a location permission is asked and if we allow then current location coordinates are displayed!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/home2.png)

In the homepage, location coordinates of current location are displayed!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/home3.png)

This is the mashup page, using google text to speech API, current description is read out!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/mashup.png)

### Android Application

This is the mobile login page!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/mobilelogin.PNG)

This is the mobile register page!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/mobileregister.PNG)

This is the mobile homepage!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/mobilehomepage.PNG)

This is how the location coordinates are displayed!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/getlocation.PNG)

This is how mashup page displays description about current coordinates!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/mobilemashup.PNG)

### YSlow 

### _login page_

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/yslowlogin1.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/yslowlogin2.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/yslowlogin3.png)

### _Register page_

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/yslowregister1.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/yslowregister2.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/yslowregister3.png)

### _Mashup page_

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/yslowmashup1.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/yslowmashup2.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab8/documentation/yslowmashup3.png)


## References

ASE Tutorial-7

http://stackoverflow.com

http://ngcordova.com/docs/plugins/

http://yslow.org/


