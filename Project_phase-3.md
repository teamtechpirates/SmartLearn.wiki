## Features:
* Created an animated launch page for the website.
* It leads to Login and Registration components with all the functionalities.
* The User Details were stored in the Mongo Database.
* Added validation messages to display any input validation errors. Used alert messages to display errors.
* Created dashboard page with search bar, which retrieves the top 10 videos of the related search.
* User profile settings modification was implemented, the updating is reflected in the Mongo DB.
* Weekly schedule can be added to the syllabus component.
* Implemented the reflection of syllabus update into the dashboard and the Database of user.
* Implemented Notification Mail for the new registerd user
* Results of registered course are gathered and populated on the Dashboard using the Google Knowledge Graph.

Implementation:
In the previous increment, we have done login and registration components with respective validations and alert messages. In this increment, we have implemented the following features.
1.	We have created a sidebar and navbar component in the components module.  
2.	Added routing for newly created components.  
3.	For registration and login added authentication using MongoDB. We have written service methods for that.    
4.	Implemented update profile component to update the user data.    
5.	The syllabus component added HTML code for the weekly syllabus. User can add a week or to delete a week.  
6.	Created video component and added code to fetch searched videos. Implemented autosuggestion for search bar.    
7.	Created Backend folder for Mongo DB connection and express js setup. In app.js written code to connect to Mongo DB.  
8.	Created user schema under the model's folder.  
9.	Created routes in route.js file.    
10.	Implemented the Syllabus Component.
 
11.	Created the Schema of Syllabus component
 
12.	Created the Syllabus service
 

13.	Updated the route.js
           
14.	Created the Google service for Knowledge
 

Design:
1.	Created Logo for our application using freelogodesign.org.
2.	When the application starts Launch page will be displayed.  
3.	When the user clicks on get started button it will navigate to the login page.  
4.	When the user entered the invalid credentials, the Error popup is alerted.  
5.	When the user registered successfully, the Login Success popup msg is alerted.  
6.	All the user credential details are stored in the User collection in MongoDB.  
7.	When User created an account by registration. The details are stored in the Mongo DB.  
8.	Users can see and edit his profile details using the settings tab in the profile dropdown.  
9.	Updated profile details are reflected immediately on the profile page.  
10.	After successful updating, an alert with a success message is popped out.  
11.	The updated details are refreshed with the user’s Db account.  
12.	Video tutorial component is implemented with the search bar.  
13.	In the Video tutorials tab, the Auto suggestions are populated, with a click on the search bar.  
14.	After a valid search, it displays the top 10 videos of the related search.  




15.	Syllabus component UI with schedule updating is implemented. Here user can add a new week and delete a week.  
16.	Schedule added by the user in the Syllabus component will be updated in the Dashboard.
Before adding the Syllabus:
 


After Adding Syllabus:
 

17.	The Updated schedule of the user is amended into his account of MongoDB.
 	

18.	After user created schedule, it is updated in the Syllabus component.
 
19.	When User clicks on the Course enrolled, Questions related to his course are displayed using Knowledge graph on the dashboard.
 
20.	When User clicks on the Course enrolled, Tutorial Links related to his course are displayed using Knowledge graph on the dashboard.
 
21.	When a new user registered a notification mail will be sent to the user MailID.
 


References:
•	https://www.w3schools.com/
•	https://www.freelogodesign.org/
•	https://sweetalert2.github.io/
•	https://angular.io/guide/form-validation
•	https://cssanimation.rocks/
•	https://getbootstrap.com/docs/4.0/getting-started/introduction/
•	https://material.io/resources/icons/?style=baseline
•	https://material.angular.io/

