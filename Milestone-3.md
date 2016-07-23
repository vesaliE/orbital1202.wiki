## Orbital Team 1202 -<img height="100" src="https://github.com/vesaliE/orbital1202/blob/master/resources/icon.png"> yumNUS 

We are using **Ionic** as our framework and **Firebase** as our backend database and using **Github** for our source code control. We have also greatly improved our UI since Milestone 2 submission and are aiming for Apollo 11. 

## What we proposed in milestone 1 and modified in milestone 2:<br />

### 1: Crowd management features
We are intending to use GPS or the camera system (if allowed) in the schools to let students determine if the canteens are crowded, thus allowing them to decide which canteen they should go.

<h4>User Story</h4>
As a user, I want to search for canteens that are not crowded when I have limited time between lessons for meals. To do this, the system should allow me to check the state of each canteen available in NUS through cameras or crowd numbers.<br />

<h4>Our decision</h4>
Access to cameras installed in NUS canteens is not given to us. Setting up our own cameras also involves costs and other permissions need to be granted as well which cannot be completed within 3 months. Therefore, we have decided not to use the cameras, but instead, using Geolocation (GPS) to track users using our apps, and process the data in order to output the crowd numbers to the users and allowed users to take photos instead and share it on the forum. <br />
### 2: Suggestion of nearby eating places
Depending on the amount of time the student has, the app can suggest places for the student to have their meals inside or outside of school (nearby shopping malls)

<h4>User Story</h4>
As a user, I also want to find nearby places to have a meal when I do not wish to have my meal in school. To do this, the system should provide me with details of other eateries outside school based on the amount of time I have available for a meal.<br />

<h4> Our decision </h4>
As per our mentor’s advice, we have decided to only concentrate on NUS eateries. The app will show the nearest eateries based the user’s current location <br />
###  3: Queue System
Adding a queue system for the canteens to queuing time. We are also considering an online payment system for students to pay for their food in NUS canteens but we are not sure if that is feasible. <br />

<h4>User Story</h4>
As a user, I want to be able to collect my food directly once it is ready without having to waste time queueing up. To do this, this system should provide me with a number, letting me know when my food is ready to be collected.

<h4>Our Decision</h4>
As per our mentor’s advice, we have decided to remove this feature as the scope will be too broad and we might not be able to finish the project within 3 months. Also, we concluded that it is not feasible to have a queue system in our current canteens as it would put too much stress on the current vendors from the extra work they need to do.

Project Gemini extensions: mobile client, iterative usability testing, application-specific feature extensions, multiple / administrative frontends, downloading of user data.
Apollo 11 extensions : project management, data security(through firebase authentication), user testing and source code control.  

### Features Implemented:<br />

<p><h4>Feature 1 - Email login and choosing of username.</h4><br />
→ This users to share as well as get information from live feed and forums.<br />
→ Logout option<br />
→ Remember me option for user if they wish not to retype every single time they logout <br /> </p>
<p><h4>Feature 2 - Reset Password Option</h4><br />
→ For users who are unable to recall their passwords or did not use the remember me function.<br /></p>
<p><h4>Feature 3 - Forum System</h4><br />
→ Allows users to update  information based on the level of crowd, share live status of canteens.<br />
→ Users can see what other users have written and acts as a secondary source of information.<br />
 → Users can also upload images to the forum.<br /></p>
<p><h4>Feature 4 - Shows different icons based on a canteen's level of crowdedness.</h4><br />
  → The crowd level in each canteen is determined by the number of people present in the database which is tracked by geolocation services using Geofire.<br /></p>
<p><h4>Feature 5 - Shows the canteens nearest to you and its crowdedness level. </h4><br />
→ Based on geolocation services, top 3 canteens nearest from your locations are shown on the home page.<br />
→ Nearby function list all canteens arranged from nearest to furthest <br /></p>
<p><h4>Feature 6 - Menu for cafes/fast food and stalls for canteens</h4><br />
→ Menu is also provided for users, especially for those who want to plan their meals, as an added incentive <br /></p>
<p><h4>Feature 7 - Map and address for food outlets included</h4> <br />
→ Based on a survey conducted, many students themselves do not have knowledge about the different food outlets available in NUS. <br />
 →  Thus we have included the address and google map for those who have the time and wish to explore other food outlets in NUS. <br /></p>
<p><h4>Feature 8 - Introduction tutorial</h4><br />
→ As per our mentor’s advice, not everyone knows the purpose of an app immediately after seeing it, therefore we decided to include a simple intro tutorial for new users to understand the symbols we are using. <br /></p>

### App Details/Features: <br />
Since Ionic framework is a hybrid mobile app,  it can also be accessed on web. 
Below we will demonstrate how a user will use our app. The video below also shows a live demonstration of how our app works. We will also show the various versions our app have been through after continuous user-testing with friends,family as well as surveys conducted to get feedback and peer evaluation comments.

