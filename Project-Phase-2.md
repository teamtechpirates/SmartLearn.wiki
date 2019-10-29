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
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/3.PNG)
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/4.PNG)

4. Implemented update profile component to update the user data.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/5.PNG)
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/6.PNG)

5. The syllabus component added HTML code for the weekly syllabus. User can add a week or to delete a week.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/7.PNG)

6. Created video component and added code to fetch searched videos. Implemented autosuggestion for search bar.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/8.PNG)
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/9.PNG)

7. Created Backend folder for Mongo DB connection and express js setup. In app.js written code to connect to Mongo DB.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/10.PNG)

8. Created user schema under the model's folder.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/11.PNG)

9. Created routes in route.js file.
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/12.PNG)
![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/13.PNG)

## Design:
1. Created Logo for our application using freelogodesign.org.
2. When the application starts Launch page will be displayed.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_2/1.PNG)