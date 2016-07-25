## Orbital Team 1202 -<img height="100" src="https://github.com/vesaliE/orbital1202/blob/master/resources/icon.png"> yumNUS 

We are using **Ionic** as our framework and **Firebase** as our backend database and using **Github** for our source code control. We have also greatly improved our UI since Milestone 2 submission and are aiming for Apollo 11. 

<h4>Data Security</h4>
For our server database, we are using Firebase. In our app, the only place where data security is important would be the storage of email and passwords. The comments submitted to users would be shown to all and would not matter. Also, the gps location stored are calculated internally and not shown to the users, hence there is no risk of a user’s location being revealed and shown to other users. 

In the storage of emails and password, Firebase has its own built in authorization system. On the client side, after a user registers with a new email and password. It is sent directly to the firebase server and an account is directly created there. We are unable to see the passwords within our database, and there are no functions calls to extract passwords either. Also, the resetting of passwords and changing of passwords are done by the server, as such there is little risk of the data leaking. As such, we believe the authorization system is quite secure and the emails and respective passwords are stored safely.

<h3>Project Gemini Extensions:</h3>   
1) Mobile Client - Able to work on both Android and Ionic Platforms   
2) Downloading of user data - downloading user comments and images from forum system   
3) Application-specific feature extensions - Minor features like remember me, changing passwords, resetting passwords, contact us added.   
4) Iterative Usability Testing - conducted multiple rounds of user testing    
   
<h3>Apollo 11 Extensions:</h3>    
1) User Testing - conducted multiple rounds of user testing   
2) Source code control - done through Github   
3) Project Management - attached copy in skylab   

 

## What we proposed in milestone 2 and modified in milestone 3:<br/>

### 1: Half done features listed above completed 
All our half done features stated in milestone 2 have been completed:
- Adding a timestamp next to each comment
- Color coding the eateries
- Adding Icons next to the eateries 

### 2: Offline food menu
An Offline food menu has been added to each canteen, which lists all the stalls available. Menus (if applicable)
have also been added to the restaurants or cafes to incentivise users to use our app.

### 3: Improving our UI 
Our UI is now completed. We have slowly developed our UI over the course of one month, asking our friends and
mentor for opinions and making changes accordingly before showing them again. We have compiled a timeline of how
our UI evolved over the past month which can be seen in "UI Changes/User Testing" in the wiki. Our final UI design is based on our mentor's suggestion of sticking to a background which is related to the app, and using related colors for 
the app in order to achieve a more professional look.

### 4: Location specific notifications
We were unable to do this due to the lack of time and also due to the lack of proper devices to test it out. (none of us have an android phone. As such we decided to leave this as=side. 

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

### Current User Stories

As a user, I want to search for canteens that are not crowded when I have limited time between lessons for meals. To do this, the system should allow me to check the state of each canteen available in NUS through crowd visualisations.

As a user, I also want to find nearby places first to eat and then decide which one to go to depending on crowd levels. To do this, the system should provide me with details of eateries nearby based on my current location. 

As a user, I want to know the details of a food outlet that I do not visit often, such as the opening hours and location. To do this, the system should provide me with details of a particular stall or cafe. 

As a user, I would like to know additional details about a food outlet through others. To do this, the system should provide me with a forum system where other users like me can share their comments and pictures. 

As a user, I would like an avenue to contact the developers so as to get help and inform them of any issues I face. To do this, the system should provide me with a contact form. 

### What feedback were given in milestone 2 evaluation? 
1. Can understand the purpose of this app. However, not very sure about the concrete benefits of the app. Perhaps more investigation is needed as to the tradeoff most NUS students make between distance of food outlet vs length of queues at that food outlet. E.g. Even if the queue length at biz canteen is extremely short, if I am currently at FASS, will I be willing to walk a much longer distance to biz canteen as compared to the Arts canteen? What percentage of NUS students are willing to walk a longer distance to avoid being stuck in a long queue? 
 >This depends on the users themselves as the main role of the app is to inform users of the current status of an outlet. The show nearby function simply tries to give the users a glimpse of the food outlets' status. Users who have more time maybe willing to travel to another area for food. For example, an user currently at FASS has 1 hour break before his next lesson in SOC, he might be more than willing to travel to biz canteen for food. This is again subjective and varies from user to user.

2. Does food quality at each of the food outlets play a role?
>Not the purpose of our app. The main aim of our app is to inform the users the level of crowdedness in a particular food outlet of interest. 

3. I think the food menu user story is a great idea. 
>Yes, we have implemented that feature. :)

4. It will be even more convenient for the user if the user can select what kind of food he wants, and the canteens are ranked based on the crowdedness. 
>Thank you for the suggestions, we will look into it as future enhancement of the app as we couldn't implement it due to time constraints. 

5. I understand that you want to use this feature to encourage the users to open your app, so their locations can be tracked. Maybe you can run a GPS service in your app at the background, so even if your App is not in focus, the location can still be tracked.
>We have looked into background geolocation services, however, we are unable to implement it as it requires a plugin worth a few hundred dollars. However, background geolocation will definitely be a future refinement of the app. 

6. Allowing us to submit pictures in lieu of comments is a good idea.
> We have implemented the feature. :) 

7. Users might be less inclined to use the offline food menu once they are familiar with the canteens, which will affect the accuracy of the crowdedness level. 
> Yes, we agree with you. However, similar to the 'waze' app,  we are depending on users to contribute on forums even though we tap on their locations. Initially we were planning to involve the stall vendors in this app by providing us information as well as start a point system where users can collect/redeem coupons for food. However, our mentor advised us that it was beyond the scope of three months. We will definitely consider this if we are given the time and resources.

8. However, I like the ping idea, which is a good form of information crowd-sourcing. It is a good solution to the problems I have raised for the crowdedness ratings so far. 
>Yes, we agree with you however, due to time constraints we were unable to do so, but will definitely be considered as a future refinement. 

###<a href="https://github.com/vesaliE/orbital1202/wiki/User-Testing-and-the-evolution-of-our-app" style="text-decoration:none;">User-testing & App Evolution </a>
###<a href="https://youtu.be/SXQJr0h7pFs" style="text-decoration:none;">View our Video</a>