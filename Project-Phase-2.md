## Features:
* Created an animated launch page for the website.
* It leads to Login and Registration components with all the functionalities.
* The User Details were stored in the Mongo Database.
* Added validation messages to display any input validation errors. Used alert messages to display errors.
* Created dashboard page with search bar, which retrieves the top 10 videos of the related search.
* User profile settings modification was implemented, the updating is reflected in the Mongo DB.
* Weekly schedule can be added to the syllabus component.
## Implementation:
In the previous increment, we have done login and registration components with respective validations and alert messages. In this increment, we have implemented the following features.

1. We have created a sidebar and navbar component in the components module.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/1.PNG)

2. Added routing for newly created components.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/2.PNG)

3. For registration and login added authentication using MongoDB. We have written service methods for that.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/3.1.PNG)
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/3.2.PNG)

4. Implemented update profile component to update the user data.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/4.1.PNG)
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/4.2.PNG)

5. The syllabus component added HTML code for the weekly syllabus. User can add a week or to delete a week.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/5.PNG)

6. Created video component and added code to fetch searched videos. Implemented autosuggestion for search bar.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/6.1.PNG)
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/6.2.PNG)

7. Created Backend folder for Mongo DB connection and express js setup. In app.js written code to connect to Mongo DB.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/7.PNG)

8. Created user schema under the model's folder.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/8.PNG)

9. Created routes in route.js file.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/9.1.PNG)
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/9.2.PNG)

## Design:
1. Created Logo for our application using freelogodesign.org.
2. When the application starts Launch page will be displayed.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/1.1.PNG)

3. When the user clicks on get started button it will navigate to the login page.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/LoginForm.PNG)

4. When the user entered the invalid credentials, the Error popup is alerted.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/LoginErrorValidation.PNG)

5. When the user registered successfully, the Login Success popup msg is alerted.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/LoginscuccessValidation.PNG)

6. All the user credential details are stored in the User collection in MongoDB.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/DBusersList.PNG)

7. When User created an account by registration. The details are stored in the Mongo DB.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/DBUserAdded.PNG)

8. Users can see and edit his profile details using the settings tab in the profile dropdown.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/profile.PNG)

9. Updated profile details are reflected immediately on the profile page.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/updatedProfile.PNG)

10. After successful updating, an alert with a success message is popped out.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/updatePopup.png)

11. The updated details are refreshed with the user’s Db account.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/UpdatedDatabase.PNG)

12. Video tutorial component is implemented with the search bar.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/videoTutorials.PNG)

13. In the Video tutorials tab, the Auto suggestions are populated, with a click on the search bar.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/AutoSugessions.PNG)

14. After a valid search, it displays the top 10 videos of the related search.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/DisplayvideoResults.PNG)

15. Syllabus component UI with schedule updating is implemented. Here user can add a new week and delete a week.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/SyllabusComponent.PNG)

## References:
* https://www.w3schools.com/
* https://www.freelogodesign.org/
* https://sweetalert2.github.io/
* https://angular.io/guide/form-validation
* https://cssanimation.rocks/
* https://getbootstrap.com/docs/4.0/getting-started/introduction/
* https://material.io/resources/icons/?style=baseline
* https://material.angular.io/

