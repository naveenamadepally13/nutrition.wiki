# Lab 2 Assignment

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

The Nutrition is an application to display the nutrition values (calories, proteins, sugar content etc.) of any searched food item. The application will first ask user to register and login in to the application withe registered username and password. After login search option is available on the screen to search any food item.Then related nutrition values for that food item are displayed on screen. User can also listen the audio of text which he has entered in the search box.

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
1. Header/Footer
We have created header and footer for the application. Header and footer will be same in all the pages. 

2. Register: This is the page where user has to create the account. Once user entered all the required details and click on Register button, all his/her details will be saved in local storage and he will be redirected to login page.
![Registration Page](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Registration%20Page.png)

3. Login:
Once the application is deployed and runs it opens the login page, where we have an option to register if it is a new user. If the user is already registered the user can login with the registered user name and password. We are using local storage to save the registered values and validating that during login. Once user enters correct email address and password he will be redirected to nutrition page.
![Login Page](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Login%20Page.png)

4. Nutrition Page:
Once user has created his account successfully and logged in to the site he will get navigated to Nutrition page. We have provided a search box for the user to check the nutrition values of food item he will enter. Values will be displayed for different nutrients. 
![Nutrition Page](https://github.com/naveenamadepally13/nutrition/blob/master/Screenshots/Nutrition%20Page.png)

Below is the screenshot of HTML and CSS code:


**Type Script Code:**


**Input:**


**Output:**


**Validation:**
Validation is implemented on all the pages for providing user friendly interface. 
Register Page: 


**Issues:**


**Conclusion:**

While working on this assignment we learned HTML5, CSS, Bootstrap, Angular 7.2.3 and Typescript.