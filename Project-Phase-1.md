## Objective :
We want to create a platform for graduate and undergraduate students who will have access to news feeds about current emerging technologies and tools, short videos from various top-rated channels on YouTube, analytics about the current job market, Topic-wise learning material from the websites. Our goal is to make sure that the content available in the app is most relevant to what is taught in the class. We also want to make sure that the content is easily accessible for the students to consume

## Features:
* Created Home page.
* Login and registration functionalities achieved using login and registration components.
* Added validation messages to display any input validation errors. Used alert messages to display errors.
* Created dashboard page.

## Implementation:

1. We have created an angular application with the routing module and also created components.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/1.PNG)

2. Added form validations for login and registration components.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/2.PNG)

3. Added sweet alert to display success and error messages.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/3.PNG)


4. Added Routing module and also defined routes.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/4.PNG)


## Design:
1. Created Logo for our application using freelogodesign.org.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/1.1.PNG)

2. When the application starts home page will be displayed.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/1.1.PNG)

3. When the user clicks on get started button it will navigate to the login page.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/LoginForm.PNG)

4. If the user enters the valid details, he will be redirected to the dashboard page.

5. If the user does not have an account, he can register using the register link on the login page. Then the user will be redirected to the registration page.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/RegistrationForm.PNG)

6. Displayed an alert for wrong login details and also on successful registration.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/errorValidation.PNG)

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/SuccessValidation.PNG)

7. Displayed error messages for input validations.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/5.1.PNG)

8. In the dashboard page, a side nav bar and top nav bar will be displayed.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/6.1.PNG)

## Project Management:
Created User stories in Git hub. Used Zen hub for the management of the project.

![](https://github.com/teamtechpirates/SmartLearn/blob/master/screenshots_1/Zenhub.PNG)

## Backend:
get-google-knowledge-graph :  
This backend service is developed in Python,  uses google serpi api to parse the google knowledge graph about the query.  We will make use of related question features from google knowledge graph links to display the results from youtube or dig more in to other related technologies. This service is crucial in gathering the links about the related topics. We will dynamically pass these related links or URLs to get-youtube-videos servoce that will produce the videos.

get-youtube-videos: This service is developed in Javascript which will just get the input from the search bar, we have optimized the search feature to only pull the recent highly viewed videos. We will replace the search bar with the dynamic input from the get-google-knowledge-graph service.
## References:
* https://www.w3schools.com/
* https://www.freelogodesign.org/
* https://sweetalert2.github.io/
* https://angular.io/guide/form-validation
* https://cssanimation.rocks/
* https://getbootstrap.com/docs/4.0/getting-started/introduction/



