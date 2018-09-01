Homework assignment can be found in Github location https://github.com/TondiToday/CS5551_11-1_ICP/tree/master/InClassProject2/index.html

Objective: 

The objective of this project was to build a simple web application with the Bootstrap and AngularJS framework to show the Weather in a given US City for the next 5 hours.

Approach:

Using the example outlined in the Tutorial (https://jsfiddle.net/meghanagabhushan/t0fn3a6h/) I outlined my Web application to run in a similar fashion. Using Angular JS, HTML and some CSS (mostly defined through bootstrap) on a single page I created a HTML application which sent JSON calls to the Weather API to find the Temperature and Weather conditions for the next 5 hours for any given US City.

Input:

The input fields for this application are simple. Two text fields, one which is written in by the user (City Name), and the other which the user scrolls through to find the correct option (State Code). I decided to do this to make it easier for the user to determine the State Code with little explanation.

Output:

The output to the UI is a statement along with icons which state the Time, Temperature and Weather Conditions at concurrent 5 hours to now. 

Screenshots:

Here you will find screenshots of the Code and the UI after a City and State have been selected.

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP2_Code1.PNG]]

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP2_Code2.PNG]]

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP2_Code3.PNG]]

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP2_Code4.PNG]]

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP2_Webpage.PNG]]

The code explanation can be found looking through the comments.


Conclusion:

The Weather Application works, however their are 2 main areas which if i had the time i would improve on. First of all would be the UI. Making a user friendly UI is critical to the success of any web application and while this application works, it could be much more user friendly. Second is error handling, at the moment the error handling for the application is minimal. An area which could definitely be improved, outputting the errors to the user for them to analyze. 

References:

https://jsfiddle.net/meghanagabhushan/t0fn3a6h/
https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.js
http://ajax.googleapis.com/ajax/libs/angularjs/1.2.1/angular-sanitize.min.js

NOTE: All development and troubleshooting was done the WebStorm and Google Chrome
