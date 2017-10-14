## CS5551 Advanced Software Engineering
##  Project Second Increment Report
##  App Name: Get On Wheels
### Team#: 4 (Elite4)
### Team Name: Elite4

### Team Members:
1. Namana Rajeswari Devi - 29
1. Gogadi Sravanthi - 15
1. Bhargavi Nadendla - 27
1. Khushbu Shashikant Kolhe - 20

# Project Increment 2
## 1.	Existing Services/ REST API:
We used : 
* Wunderground API for weather
* TMDB API for movies
* Google Places API for shopping malls
* Zomato API for restaurants



## 2.	Detail Design of features:

Wireframe mockups for the complete application, class diagram, sequence diagram, use case diagram have been completed in the first increment.

### 2.1 Architecture Diagram:

In increment 2  we have decided to implement Ionic 2 application using angular 2 and hence implemented an ionic 2 app. The architecture diagram of ionic 2 is as follows: 
![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/master/increment2/GetOnWheels/Documentation/11.jpg)

## 3. Testing:

We have performed the following tests: 
1. Whether the user is able to successfully register his name and password. The registered details are stored in the firebase.
2. The user should then login in with his correct details and must be redirected to the home page of the application.
3. Gmail and Facebook Oauth logins must redirect the user successfully to the application’s home page.<br><br>
![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/test.JPG)

## 4. Implementation (Ionic 2 App):

When GetOnWheels app is opened the user sees the following login page. Where existing user can login and new user can sign-up.

#### Login Page:

When GetOnWheels app is opened the user sees the following login page. Where existing user can login and new user can sign-up.

![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/e381a0dffdf72ebeec568184ab425d31b6a8e094/increment2/GetOnWheels/Documentation/0.PNG)
![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/e381a0dffdf72ebeec568184ab425d31b6a8e094/increment2/GetOnWheels/Documentation/1.PNG)

#### Registration Page:

![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/e381a0dffdf72ebeec568184ab425d31b6a8e094/increment2/GetOnWheels/Documentation/2.PNG)


#### Movies Page:

Here user will have an options to choose to navigate either to Movie Theatres Around Page or Movie Around Page.

![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/e381a0dffdf72ebeec568184ab425d31b6a8e094/increment2/GetOnWheels/Documentation/3.PNG)

#### Movie Theatres Around Page:

Based on the user location, the nearby theatres with in a certian radius will be displayed on the map and the names of those theatres and their rating if available will be displayed below the map. 

![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/e381a0dffdf72ebeec568184ab425d31b6a8e094/increment2/GetOnWheels/Documentation/4.PNG)

#### Movie Around Page:

All the movies currently playing in the theatres will be displayed along with their popularity. 

![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/e381a0dffdf72ebeec568184ab425d31b6a8e094/increment2/GetOnWheels/Documentation/5.PNG)

![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/e381a0dffdf72ebeec568184ab425d31b6a8e094/increment2/GetOnWheels/Documentation/6.PNG)

Upon clicking a movie its details will be displayed.

![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/e381a0dffdf72ebeec568184ab425d31b6a8e094/increment2/GetOnWheels/Documentation/7.PNG)

#### Facebook Login Page:

 Updated Home page with Facebook Login using cordova plugin

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/HomePage.png)

#### Facebook Web:

Ionic serve doesn’t support cordova browser plugins . 

Refer [Ionic serve doesn't support cordova plugins](https://github.com/ionic-team/ionic-cli/issues/354) . Therefore  either run  it on a hardware device or by executing the command $ ionic cordova run browser . 

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/Facebook_page1.png)

#### Facebook Web: On clicking login

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/FaceBook_Page2.png)

#### Facebook Web: After Login

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/FaceBook_LoggedOUT.png)

#### Restaurants Near Me:
On clicking restaurants tab users current location is detected and based on current location restaurants in that area are displayed. The restaurants along with its name, type of cuisine and cost for two people is displayed.

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/RestaurantPage1.png)

#### Restaurant Information
On clicking on any of the restaurants, user is navigated to next page where that restaurants information in detail is displayed.

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/Restaurants%20page%202.png)<br>
### Shopping:
On clicking the shopping icon in the bottom tab, a user is navigated to the page where all the nearby shopping malls are listed down by fetching the current location of the user. In the top pane, the locations of the malls and the current user location are marked in google-map with markers.

The user can see the detailed information of each mall by clicking “view”.

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/final1.JPG)<br>
### Malls Info Page:

On clicking view of a particular mall, the user is redirected to a page where the detailed information like image, address, mobile number and locality of the mall are shown. <br><br>
![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/final2.JPG)<br>
### Get Detailed Reviews:

The user can also view the reviews of the shopping mall with the reviewer name, rating given and the comment he made regarding the shopping mall.<br><br>
![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/final3.JPG)<br>

### Firebase:
A successful registration leads to the storage of the details of the user in the firebase.

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/firebase2.png)

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/firebase.JPG)

### Weather:

#### Weather Page:

A successful login leads to the below page which gives the current weather information of the user’s location. By fetching the user’s geo-location and making a call to “Wunderground” weather api, it displays the current condition of the weather, temperature and some parameters related to the weather that can be seen.

The user can also see the forecast for the whole day by clicking “How is today?”

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/weather.JPG)

#### Forecast Page:

The user is redirected to the forecast page upon clicking. It lists out the hourly information of weather forecast information for the next 12 hours.

![](https://github.com/rajeswari-namana/Get-On-Wheels-Project/blob/master/increment2/GetOnWheels/Documentation/weatherforecast.JPG)



## 5. Project Management:

### 5.1 Burndown Chart:

![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/master/increment2/GetOnWheels/Documentation/8.PNG)

### 5.2 Contribution:

1. Namana Rajeswari Devi - 25%
1. Khushbu Shashikant Kolhe - 25%
1. Gogadi Sravanthi - 25%
1. Bhargavi Nadendla - 25%

![](https://raw.githubusercontent.com/rajeswari-namana/Get-On-Wheels-Project/master/increment2/GetOnWheels/Documentation/9.PNG)

### 5.3 Authors & Work Completed:

All the work for increment 2 has been completed by the team members.

**1. Rajeswari Devi Namana(ClassID: 29)** - Design of Login Page, Registration Page, implementation of Movies Page which is the introduction page to movies part, Movie Theatres Around Pages - diplays the location of nearby theatres on a map, their names and rating, Movies Around Page - displays currently playing movies and their details. Creation of Zenhub issues, involved in integration and documentation.

**2. Khushbu Kolhe(ClassID: 20)** -  Designing and Implementation of  restaurant part and implemented facebook login. Displayed the list of restaurants in radius of 10km from the current location. On click of every list item the restaurant details will be displayed. Implemented facebook login using cordova plugin. Involved in integration and documentation.

**3. Bhargavi Nadendla(ClassID: 27)** - Designed and implemented Weather page which gives the information of current weather for current location of the user, Weather forecast page which gives the hourly forecast of the weather for the next 12 hours. Implemented Google login and Firebase Email/Password login. Involved in integration and documentation.

**4. Sravanthi Gogadi(ClassID: 15)** - Designed and implemented Shopping Module which displays the list of shopping malls along with the google maps with pointers. On clicking each item the user gets the details of the mall like address, mobile number and reviews. The reviews include author name, image and comment made by him. Involved in documentation and final integration.

## 6. Bibliography:
1. https://ionicframework.com/docs/
1. https://www.themoviedb.org/documentation/api
1. https://openweathermap.org/api
1. https://developers.google.com/places/
1. https://opentable.herokuapp.com/
1. https://developers.facebook.com/docs/
1. https://developers.zomato.com/documentation

## 7. Link to source code:

[GetOnWheels Code](https://github.com/rajeswari-namana/Get-On-Wheels-Project/tree/master/increment2/GetOnWheels)	