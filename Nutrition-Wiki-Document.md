# Lab 2 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to develop a single page application along with session storage, using bootstrap and angular, which will allow the user to register,login and search for the nutrition values of any food item.And also to implement text to speech functionality.

### Languages Used:

HTML, CSS, Typescript

### Tool Used: 

WebStorm, GitHub

### Framework Used:

Bootstrap-4, Angular-7.2.3

### Introduction:

The Nutrition application is a single page application to display the nutrition values of any searched food item. 
The application will allow the user to register and login in to the application withe registered username and password.After login search option is available on the screen to search any food item.Then related nutrition values for that food item are displayed on screen.

### Design/Implementation:

**Develop Angular Project:**

In order to create a Angular project we have followed below steps:
1. Created new angular project using command: **ng new nutrition**. This will create all the files and install packages required for any angular project.
2. Navigate to project directory: **cd nutrition**
3. Installed tsLint using command: **npm install tslint typescript**
4. Installed Bootstrap using command: **npm install bootstrap**
5. In order to run the default angular project run the command: ng-serve. It will build the app and will start the web server on port 4200. To open the application on browser we used URL: http://localhost:4200/
5. Added login, register and nutrition components in project using command: **ng generate component login** , **ng generate component register** , **ng generate component nutrition**

**Wireframe:**

Before creating a UI of application we have created a draft wireframe.


**UI Design:**

The application is divide into 3 main components:

1.Login:
 Once the application is deployed and runs it opens the login page, where we have an option to register if it is anew user. If the user is already registered the user can login with the registered user name and password.We are using session storage concept to save the registered values and fetching them during login.V

 Below is the screenshot of HTML and CSS code:
In this weather.component.html file we have created the template for weather report and added validations, data binding.
![HTML Code](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/HTML_Code1.png)

![HTML Code](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/HTML_Code2.png)

![CSS Code](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/CSS1.png)

![CSS Code](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/CSS2.png)

**Type Script Code:**

In this **weather.component.ts** file we have added code for accessing the data from api given using http client get method.

![Typescript Code](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/TS_Code.png)

**Input:**

![Input](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/Input.png)

**Output:**

![Output](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/Output.png)

**Validation:**

Validations are added to guide user if any incorrect input is provided. On the load of the web application a message is displayed on the right side box instructing user to enter the state code, city name and click on button. 
![General Message](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/General%20Instruction.png)

If any incorrect state code or city name is entered and click on button error message will be displayed in the right grid asking user to enter the correct values.
![Error Message](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/ErrorMessage.png)

For validation we have used *ngIf="condition".


**Issues:**

[API](http://api.wunderground.com/api/36b799dc821d5836/forecast/q/CA/San_Francisco.json) for getting hourly forecast provided in the Lab-2 Assignment was not returning the hourly forecast instead it was returning day-night forecast. We have checked this with TA and after her confirmation we are using hourly forecast API provided by **wunderground**.

Correct API that we are using in Assignment: http://api.wunderground.com/api/36b799dc821d5836/hourly/q/MO/kansas%20city.json

**Conclusion:**

While working on this assignment we learned HTML5, CSS, Bootstrap, Angular 7.2.3 and Typescript.