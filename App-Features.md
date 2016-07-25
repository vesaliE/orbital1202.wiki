Ionic is a hybrid mobile app, as such our app will be able to function on both android and ios. Below we will elaborate more about our app with screenshots and descriptions.  
_Images shown here are taken with dummy values in the server_
  
<h3>Splashscreen, App Icons, and Favicons</h3>
<img src="https://github.com/vesaliE/orbital1202/blob/master/Appscreenshots/Simulator%20Screen%20Shot%2020%20Jul%202016%2C%201.04.13%20PM.png" width="200px">
<img src="https://github.com/vesaliE/orbital1202/blob/master/Appscreenshots/Screenshot_20160720-130246.png" width="200px">
<img src="https://github.com/vesaliE/orbital1202/blob/master/Appscreenshots/Simulator%20Screen%20Shot%2020%20Jul%202016%2C%2012.45.34%20PM.png" width="200px">  
  
<h3>Login Page</h3>
<img src="https://github.com/vesaliE/orbital1202/blob/master/appFinalscreenshots/loginPageFINAL.png" width="200px">
<img src="https://github.com/vesaliE/orbital1202/blob/master/appFinalscreenshots/errorMessageFINAL.png" width="200px">
<img src="https://github.com/vesaliE/orbital1202/blob/master/appFinalscreenshots/errorMessageRegisterFINAL.png" width="200px">  
The app starts off with a login screen where the users will need to login. 
Upon logging in, the application will obtain and store the location of the user in the Firebase server. 
  
Users can also sign up and register here if they do not have an account yet. There is also a Remember me checkbox, which enables user to sign in easily without having to go through the trouble of repeatedly typing their email and password each time they open the app. ‘I forgot my password’ options enables users to reset their password in the event they have forgotten their password. Appropriate error messages are also added as shown above, if the user fails to enter a correct password or forgot to fill out a particular information during registration or login.  
  
<h3>Home Page</h3>
<img src="https://github.com/vesaliE/orbital1202/blob/master/appFinalscreenshots/yumNUSHomeFINAL.png" width="200px">
<img src="https://github.com/vesaliE/orbital1202/blob/master/appFinalscreenshots/intro2.png" width="200px">
<img src="https://github.com/vesaliE/orbital1202/blob/master/appFinalscreenshots/sideMenuBarFINAL.png" width="200px">  
Upon logging in, user is redirected to the main yumNUS page. Top 3 picks specify the nearest three food outlets based on your location, which is this case is off since an emulator is used for the screenshots. The major 4 icons redirect users to the nearest outlets, list of canteens, cafes or fast food.  

However, if a user has just registered and is logging in for the first time, they will be instead redirected to a one time tutorial page as shown in the second picture. This serves to give new users an idea of how to use the app and what each icon means.  
  
If users want to access the tutorial again, the can find it in the side menu as shown on the third picture. Other options provided in the side menu bar, serves more of an administrative purpose, such as changing password, and also providing a tutorial for first time users.  
  
<h3>Nearby Page</h3>
<img src="https://github.com/vesaliE/orbital1202/blob/master/appFinalscreenshots/showNearByFINAL.png" width="200px">  
The Nearby function in the main page brings us here. 
Eateries nearby the user's current location will be displayed with distance from where they are as well as 
the type of eatery (cafe, canteen or fast food). 
We have color coded these eateries according to its crowd level: Green for empty, Orange for crowded, and red for packed.  
  
The percentage of the crowd is also shown next to each canteen. This is calculated by the number of users in the each of the location and dividing it by the total capacity to obtain the percentage displayed. (Currently dummy values are used in the app) During the calculation, if the users in the database have been there for more than 20min, it will be removed to ensure that the information is as new as possible.




