### Name: Sreelakshmi Nandanamudi 
### Class ID: 60 

Complete the following tasks with Ionic Framework:

1. Create a basic login with 2 buttons “Login” and “Register”

   * On clicking “Login” button, user should be navigated to “Home” page
   * On clicking “Register” button, user should be navigated to “Registration” page

2. Home page should have a Mashup using at least Two Web Services(refer to the web services from the following link). One of them should be from the list of knowledge services and they should be different from the two services you used in your Lab 3 assignment.

3. Also create a mobile application related to your project.Application should have good UI/UX. Design a good UI using a wireframe tool.

4. Write at least 3 unit test cases related to your application.

## Ionic Mashup Application

### Description

I have created an ionic mashup web application. The API'S used are _google knowledge graph api and google text to speech api_. The first api that I used is a knowledge service api. It's main function is to enhance the google search results much better collected from various sources and also display the search results and brief description about search query. The second api that I have used is a text to speech api, the data that I parsed from knowledge graph api is passed to text to speech api and the output is read as a speech.

I have parsed the json data output given by the knowledge graph api and extracted the articleBody message which gives an introduction about search query. This message is passed to speech to text api and then this message is read aloud.

I have also created a login and registration page for users. They have to login first with the correct credentials and if they are corrected then user will be re-directed to the home page. If not then user will be prompted to add correct credentials. If the user is a new user, then he can go to the registration page and add details to get credentials. With those details user can log in and get access to the home page which is ionic mashup page.

These are the wireframes:

### _Login Page Wireframe:_

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/login%20wireframe.PNG)

### _Registration Page Wireframe:_

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/Register%20wireframe.PNG)

### _Home Page Wireframe:_

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/homewireframe.PNG)

These are the screenshot outputs in both android and web platforms:

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/Screenshot_1.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/Screenshot_2.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/Screenshot_3.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/Screenshot_4.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/Screenshot_5.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/Screenshot_6.png)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/ionic_1.PNG)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/ionic_2.PNG)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/ionic_3.PNG)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/ionic_4.PNG)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/ionic_5.PNG)

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/ionic_6.PNG)

These are the unit test cases!!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab7/documentation/unit_testpic.PNG)
