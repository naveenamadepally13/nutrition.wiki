# Lab 3 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to develop an application using bootstrap and angular, which will allow the user to register, login and search for the nutrition values of any food item and also to maintain the track of registered and logged in users in local storage. The application will also provide feature of listening the text(food item) that user will enter to search nutrition values.

### Languages Used:

HTML, CSS, Typescript

### Tool Used: 

WebStorm, GitHub

### Framework Used:

Bootstrap-4, Angular-7.2.3

### Introduction:

The Nutrition is an application to display the nutrition values (calories, proteins, sugar content etc.) of any searched food item. The application will first ask user to register and login in to the application with registered username and password. After login search option is available on the screen to search any food item. Then related nutrition values for that food item are displayed on screen. User can also listen the audio of text which he has entered in the search box.

### Design/Implementation:

**Develop Angular Project:**

In order to create a Angular project we have followed below steps:
1. Created new angular project using command: **ng new nutrition**. This will create all the files and install packages required for any angular project.
2. Navigate to project directory: **cd nutrition**
3. Installed tsLint using command: **npm install tslint typescript**
4. Installed Bootstrap using command: **npm install bootstrap**
5. In order to run the default angular project run the command: ng-serve. It will build the app and will start the web server on port 4200. To open the application on browser we used URL: http://localhost:4200/
5. Added login, register and nutrition components in project using command: **ng generate component login** , **ng generate component register** , **ng generate component nutrition**

**UI Design:**

The application is divide into 4 main components:

**1. Header/Footer**:

We have created header and footer for the application. Header and footer will be same in all the pages. 
![Header_Footer](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Header_Footer.png)

**2. Register**: 

This is the page where user has to create the account. Once user entered all the required details and click on Register button, all his/her details will be saved in local storage and he will be redirected to login page.
![Register Page](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Registration_Page.png)

**3. Login**:

Once the application is deployed and runs it opens the login page, where we have an option to register if it is a new user. If the user is already registered the user can login with the registered user name and password. We are using local storage to save the registered values and validating that during login. Once user enters correct email address and password he will be redirected to nutrition page.
![Login Page](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Login_Page.png)

**4. Nutrition Page**:

Once user has created his account successfully and logged in to the site he will get navigated to Nutrition page. We have provided a search box for the user to check the nutrition values of food item he will enter. Values will be displayed for different nutrients. Along with that we have provided text to speech conversion feature for the user to listen the text he has entered in the search box. Near the search button we have provided 'Play' button which will play the audio of text entered in search box.
![Nutrition Page](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Nutrition_Page.png)

Below is the screenshot of HTML and CSS code:

**Login Page HTML**
![Login HTML](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Login_Page_HTML.png)
**Login Page CSS**
![Login css](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Login_css.png)
**Header Footer HTML**
![Header Footer HTML](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Header_Footer_HTML.png)
**Register Page HTML**
![Register HTML](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Register_Page_HTML.png)
**Register Page CSS**
![Register CSS](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Register_css.png)
**Nutrition Page HTML**
![Nutrition HTML](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Nutrition_Page_HTML.png)
**Nutrition Page CSS**
![Nutrition CSS](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Nutrition_css.png)

**Type Script Code:**

In angular solution we have created different components for each page.

**Register**: 

In this component we are allowing user to create account by providing his information. All the information of the user is stored in local storage. Since in local storage data is stored in the form of key value pair hence we are creating one key value entry for each user. Key will be the email address of the user and all the information of the user (first name, last name, email address and password) are stored as value in JSON format.
![Register Code](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Register_TS.png)

**Login**:
 
In this component we are asking user to enter valid email address and password to login to the application. We are validating user's entered email address and password with the values saved in the local storage. While validating we match the keys in local storage with the email address of the user. If we found any key with email address we fetch the value of the key and parse the JSON to check the Password with the one entered by the user. If the information is correct, the user will be navigated to nutrition page.  
![Login Code](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Login_TS.png)

**Nutrition**: 

In this component we have provided search box to enter the name of food item. Once user enter any food item name and click on search button, we are passing the text to API and fetch the nutrients of food item. Along with that we have provided a feature to listen the text entered in search box. For that we have imported library and passing text value to the **speak** function which returns the audio of text.
![Nutrition Code](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Nutrition_TS.png)

**Angular Service**:

We have implemented angular service to display logged in user's name on nutrition page.
![Service TS](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/service_TS.png)

**Input:**
![Input](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Input.png)

**Output:**
![Output](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Output.png)

**Validation:**

Validation is implemented on all the pages for providing user friendly interface. We are validating the incorrect login details, password mismatch, empty search string and displaying user friendly message to user.
![Error 1](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Error_1.png) 
![Error 2](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Error_2.png)
![Error 3](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Error_3.png)
![Error 4](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Error_4.png)
![Error 5](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Error%205.png)

**Issues:**

As per the Lab 3 assignment, we were trying to consume IBM Watson text to speech API. But recently, authentication process of API is changed to IAM. Hence after discussing with TA we are using one text to speech converter library to display audio of text entered by user in search box.

**Conclusion:**

While working on this assignment we learned the concept of local storage, services and routing between different components.