## Project: Shopping Cart

### App/Project Requirements 
An application to demonstrate placing orders for products with a shopping cart and to manage users.

### Description/Rules/Diagram-UML/Screen Shots/Code/Github Link
https://github.com/rimendoz86/WizardWarriors/

### Folder/Files Layout
│   filetree.txt
│   index.html
│   jsconfig.json
│   
├───.vs
│   │   ProjectSettings.json
│   │   slnx.sqlite
│   │   VSWorkspaceState.json
│   │   
│   ├───config
│   │       applicationhost.config
│   │       
│   └───ShoppingCart
│       └───v15
│               .suo
│               
├───.vscode
│       settings.json
│       
├───assets
│       apple.jpg
│       banana.jpg
│       orange.jpg
│       
├───Database
│   ├───00-Database
│   │       Database.sql
│   │       Security.sql
│   │       
│   ├───01-Tables
│   │       entity_order.sql
│   │       Product.sql
│   │       User.sql
│   │       xref_order_product.sql
│   │       
│   └───02-SavedQueries
│           Users_Save.sql
│           
├───scripts
│       App.js
│       Binding.js
│       Controller.js
│       Model.js
│       Models.js
│       View.js
│       
├───styles
│       style.css
│       
└───_API
    │   APIBase.php
    │   Models.php
    │   
    ├───Controllers
    │       Login.php
    │       Order.php
    │       Product.php
    │       User.php
    │       
    └───Data
            Connection.php
            Repository.php

 ### Describe Where and How in-code were the follow concepts used,
1. MVC - How you delineated your objects
The Javascript project is Broken into an MVC Pattern Each singleton is it's own file and each model is in the models.js
PHP is a Object Factory Using Repository Pattern, APIBase and Connection are the factories and the models are based on the controller and a shared models are in a Models.php file.
2.  Objects - Javascript/PHP - Serialization Passing info with Javascript Objects to PHP Objects with Cookies
Serialization is used when passing the request body and request from and to the AJAX request in Models.js and the API Endpoint in APIBase.php;
3.  Reading/Writing Files/Local Storage JSON - Javascript
This project is a SPA/Single Page Application.
The shopping cart in it's entirety is stored in local storage to save the data in between page refresh and also when the user returns to the site.
The user credentials are stored in the Backend PHP session storage for security reasons. No local or session storage is used in the Front end.
4.  Databases SQL - Identify Entities, Xref, and Enum Tables
This database uses xref and entity tables for the management of the survey questions, answers and survey assignments.
Using AJAX calls and the php api users can: 
* login, 
* register, 
* Get a list of products,
* submit an order. 
* read and update user information through table and form.
5.  Form Validation - Reqular Expressions 
 This project contains a regex class and extension method defined in Models.php
6.  User-Admin-Login
TestAdmin:TestPass is an admin account and can add and update Surveys and Questions
All other users: are User account that can see and submit survey responses.
7.  Cookies - Sessions - Securing Pages
The only cookie used is for the PHP session
The authentication session is stored in the Backend/PHP for security reasons, once logged in any user based queries made are pulled from the session data instead of the request.

Extra Credit - pthreads Parallel processing
Asynchronous code is used in each AJAX request using JS Promise. This sends the command to the event cycle and continues script execution for the next MicroTask/Callback event. this allows full application usage without page navigation. 