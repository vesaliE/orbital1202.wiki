## Orbital Team 1202 -<img height="100" src="https://github.com/vesaliE/orbital1202/blob/master/resources/icon.png"> yumNUS 

We are using **Ionic** as our framework and **Firebase** as our backend database and using **Github** for our source code control. We have also greatly improved our UI since Milestone 2 submission and are aiming for Apollo 11. 

<h4>Data Security</h4>
For our server database, we are using Firebase. In our app, the only place where data security is important would be the storage of email and passwords. The comments submitted to users would be shown to all and would not matter. Also, the gps location stored are calculated internally and not shown to the users, hence there is no risk of a user’s location being revealed and shown to other users. 

In the storage of emails and password, Firebase has its own built in authorization system. On the client side, after a user registers with a new email and password. It is sent directly to the firebase server and an account is directly created there. We are unable to see the passwords within our database, and there are no functions calls to extract passwords either. Also, the resetting of passwords and changing of passwords are done by the server, as such there is little risk of the data leaking. As such, we believe the authorization system is quite secure and the emails and respective passwords are stored safely.

Project Gemini Extensions:
1) Mobile Client - Able to work on both Android and Ionic Platforms
2) Downloading of user data - downloading user comments and images from forum system
3) Application-specific feature extensions - 
4) Multiple / Administrative Frontends - multiple templates created for users 
5) Iterative Usability Testing - conducted multiple rounds of user testing 

Apollo 11 Extensions: 
1) User Testing - conducted multiple rounds of user testing 
2) Source code control - done through Github 
3) Project Management - attached copy in skylab 

 

## What we proposed in milestone 2 and modified in milestone 3:<br/>

### 1: Half done features listed above
All our half done features stated in milestone 2 have been completed:
- Adding a timestamp next to each comment
- Color coding the eateries
- Adding Icons next to the eateries 

### 2: Offline food menu
An Offline food menu has been added to each canteen, which lists all the stalls available. Menus (if applicable)
have also been added to the restaurants or cafes to incentivize users to use our app.

### 3: Improving our UI 
Our UI is now completed. We have slowly developed our UI over the course of one month, asking our friends and
mentor for opinions and making changes accordingly before showing them again. We have compiled a timeline of how
our UI evolved over the past month which can be seen in "UI Changes/User Testing" in the wiki. Our final UI design is based on our mentor's suggestion of sticking to a background which is related to the app, and using related colors for 
the app in order to achieve a more professional look.

### 4: Location specific notifications
We were unable to do this due to the lack of time and also due to the lack of proper devices to test it out. (none of us have an android phone. As such we dedcided to leave this as=side. 

## Features Implemented:<br />

<p><h4>Feature 1 - Email login and choosing of username.</h4>
→ This users to share as well as get information from live feed and forums.<br />
→ Logout option<br />
→ Remember me option for user if they wish not to retype every single time they logout <br /> </p>
<p><h4>Feature 2 - Reset Password Option</h4>
→ For users who are unable to recall their passwords or did not use the remember me function.<br /></p>
<p><h4>Feature 3 - Forum System</h4>
→ Allows users to update  information based on the level of crowd, share live status of canteens.<br />
→ Users can see what other users have written and acts as a secondary source of information.<br />
 → Users can also upload images to the forum.<br /></p>
<p><h4>Feature 4 - Shows different icons based on a canteen's level of crowdedness.</h4>
  → The crowd level in each canteen is determined by the number of people present in the database which is tracked by geolocation services using Geofire.<br /></p>
<p><h4>Feature 5 - Shows the canteens nearest to you and its crowdedness level. </h4>
→ Based on geolocation services, top 3 canteens nearest from your locations are shown on the home page.<br />
→ Nearby function list all canteens arranged from nearest to furthest <br /></p>
<p><h4>Feature 6 - Menu for cafes/fast food and stalls for canteens</h4>
→ Menu is also provided for users, especially for those who want to plan their meals, as an added incentive <br /></p>
<p><h4>Feature 7 - Map and address for food outlets included</h4>
→ Based on a survey conducted, many students themselves do not have knowledge about the different food outlets available in NUS. <br />
 →  Thus we have included the address and google map for those who have the time and wish to explore other food outlets in NUS. <br /></p>
<p><h4>Feature 8 - Introduction tutorial</h4>
→ As per our mentor’s advice, not everyone knows the purpose of an app immediately after seeing it, therefore we decided to include a simple intro tutorial for new users to understand the symbols we are using. <br /></p>


### <a href="https://github.com/vesaliE/orbital1202/wiki/App-Features" style="text-decoration:none;">App Details/Features: <br /></a>
Since Ionic framework is a hybrid mobile app,  it can also be accessed on web. 
Below we will demonstrate how a user will use our app. The video below also shows a live demonstration of how our app works. We will also show the various versions our app have been through after continuous user-testing with friends,family as well as surveys conducted to get feedback and peer evaluation comments.

<a href="https://youtu.be/SXQJr0h7pFs"><h4>View our Video</h4></a>