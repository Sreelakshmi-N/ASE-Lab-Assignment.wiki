# **Question:**

Using Node.js Express Framework, complete the following tasks.

1. Create a Private REST service that is Mashup of at least two public REST services.

2. Use this private web service in your web/mobile/hybrid application

3. Try to use a different web service and create some good use case

4. Application should have good UI/UX.

# **Rest Services Mashup Application**

## **Description**

This REST Service mashup application is a mashup of two API'S they are as follows:

1. Google Knowledge Graph Search API

2. Dandelion text classification analysis API

### **Google Knowledge Graph Search API:**

The Knowledge Graph Search API lets you find entities in the Google Knowledge Graph.

Getting a ranked list of the most notable entities that match certain criteria.

Predictively completing entities in a search box.

Annotating/organizing content using the Knowledge Graph entities.

### **Dandelion text classification analysis API:**

This API classifies short documents into a set of user-defined classes. It's a very powerful and customizable tool for 

text classification, and defining your own models.

### **The Rest Mashup Application consists of the following pages:**

### **Home Page**

TestRest js page

Server js page

Client js page

privrst js page

Result page

Final result page

### Home Page

The Home page consists of a text field and three buttons they are:

Search field

Click button

Another search button

Classify button

The search field takes in the input that we need to enter to get the knowledge graph output analysis. So in this field, we write the text that we need to get google knowledge graph analysis for. There are three buttons, where the click button when triggered, redirects you to the knowledge graph analysis JSON data and we parse the data here so that the data is presented in an user-friendly format. When we click on another search button it boots up the page so that another search entry is accepted and when classify button is triggered it `redirects to another API service i.e. dandelion API, a semantic text analysis service where the output thrown by knowledge graph API is taken as input and this text is analyzed, finally yielding the output which is estimating what topic the text is referring to.

### TestRest js page

In the TestRest.js page, there is code implementation for both public REST services firstly there are three functions for each button i.e. what should happen when each button is triggered. So in the testrest page first there is an implementation for google knowledge graph API and how to get the extracted analysis data in a readable output then there is an implementation for Dandelion API to do semantic text analysis to place in what department the text is more likely to be in.

### Server js page

In the Server.js page, we create Server which is similar to Apache HTTP Server and make the server run, so that we can launch our application in this server. So, the server created will have HTTP Request and Returns and Request is made by a client through browser or console and then return the response accordingly.

### Client js page

In the Client.js page, we handle the responses in contrast with the server where it handles requests. So, the requests are passed to server and response is found in form of a URL, where URL pattern for home page is mentioned so that the response can be viewed by the user.

### privrst js page

This is a private rest service page and basing on output data thrown by the dandelion API which gives the probability score for each section. The probability such that the text input given belongs to that particular area. So in my rest service I have collected these all scores and compared them. On comparing, the area which corresponds to highest probabilty score is selected and thus gives an output saying at the end that this area is more suitable for text input given.

### Result page

The result page is nothing but simply the output of the mashup of both public services i.e. the final output of all areas and their probability scores for the text belonging to that particular area. So, this is the intermediate output page for mashup of public REST Services.

### Finresult page

The finresult page is nothing but the final output of my private REST Service and public REST Services mashup. This page displays the highest probable area for what the given text is suitable for. This is all about finresut page.

## Screenshots

### Web Application

This is Server.js running for setting up the HTTPServer for handling requests!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab9/documentation/Screenshot_1.png)

This is the Client.js running for handling the responses and also for setting the URL pattern

for home page so that the response is presented in an user-friendly format!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab9/documentation/Screenshot_2.png)

This is the main home page of my application and above you can see that it is running on HTTPServer that we created!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab9/documentation/Screenshot_8.PNG)

This is giving in input in search text field so that the we get output from google knowledge graph search API !!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab9/documentation/Screenshot_3.png)

This is the output we get from knowledge graph search API after we write in the input!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab9/documentation/Screenshot_4.PNG)

This is the intermediate output that we get when we also have another public rest service API i.e.

Dandelion text classification API where we show the probability scores for the given data to be in

that particular area!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab9/documentation/Screenshot_5.PNG)

This is the button at the end to use my private rest service, where highest of all probability scores is determined and 

the corresponding area to that score is taken.

So, in the end we show that the given text is more likely to be placed in that area!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab9/documentation/Screenshot_6.PNG)

This is the final output of both public REST Services and private rest service i.e. the whole final output of my REST 

Mashup Application!!

![](https://github.com/Sreelakshmi-N/ASE-Lab-Assignment/blob/master/Lab9/documentation/Screenshot_7.PNG)



