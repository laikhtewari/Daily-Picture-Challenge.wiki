Welcome to the Daily-Picture-Challenge wiki!

#Objective

My app, -----, creates a daily challenge for users to complete by taking a photo. Other users can then vote for photos, and at the end of the day, the photo with the most votes will be featured. This app aims to "gameify" and add a competition to photosharing. 

#Audience

Anyone who uses social media outlets, particularly photo sharing apps such as Instagram, and is looking for an exciting way to connect

Likely teens to adults (15-30 yrs old)

#Experience

Carter, a 16-year-old Junior at Menlo-Atherton high school. She had an Instagram, but didn't really use it until she took a photography class 3 years ago, and then she began using the photo-sharing app daily. However, she now feels photo-sharing has become boring, and it needs something new. So she now uses the daily picture challenge app because of its new take on photo-sharing. She opens the app each morning to check out the new challenge. Later through the day, while she is bored in class or is taking a break from studying, she checks the app to see the cool and artsy photos users from around the world have posted. Although she doesn't post her own posts for the challenge frequently, she upvotes and downvotes photos every time she opens the app.

Brad, a 21-year-old photography student at RISD loves the exhilarating rush of competition. He ran track in high school and although he wasn't the fastest, he still wanted to compete. Now in college, he gets to take photos everyday, but he still misses the competition. When he found out about the daily photo sharing app, he was ecstatic. He opens up the app each morning after waking up to check the challenge. Then, throughout the day, he searches for the best composition to win the challenge. He even got featured for his picture of horseshoes and clovers for the "lucky" challenge. 

#Technical

##External Services  

- Parse: storing accounts, photos, upvotes

##Screens

Login: Allows user to sign up or login  
↓  
Today's pictures: Displays day's challenge at top along with time remaining, shows the most recent pictures/pictures with greatest votes for that day's challenge  

Take a picture: Takes user to camera where they can take a photo

##Views/View Controllers/Classes

###Views

-login  
-Tab bar 1: Today's pics  
-Tab bar 2: Take a pic

###View Controllers

-login view controller  
-todays pics view controller  
-take pic view controller

###Classes

- picture class: stores pic file, votes 
- vote class: stores from which user, which picture  
- flagged content class: points to a picture, points to a fromUser
- challenge class: gets challenges from class every day and then displays them  
- parse helper class

##Data Models

- user: email address, password, username  
- picture class: stores pic file, votes (each upvote is +1, each down vote is -1, so if a pic gets 3 up and 2 down, the final vote is 1)    
- vote class: stores from which user, up or down vote, which picture  
- flagged content class: points to a picture, points to a fromUser
- challenge

#MVP Milestones

Make wireframes design - 1 day  
Make basic Xcode layout - 1 day  
Set up Parse - 1 day  
Create ability to take pics and put them on the today's pics tab - 2 days  
Get all the pics from parse and put them in the today's pics tab - 2 days  
implement ability to upvote or downvote pics - 3 days  
Display the challenge and then update everyday - 3 days   
Implement ability to flag posts as inappropriate - 3 days
Add notifications to remind users to log on, take photos, etc and to notify of vote status every x hours - 3 days

-------------------------------------------------------------------
19 days * 1.2 (for buffer) = 23 days

##Week of July 13
- [x] Make wireframes design - 1 day
- [x] make basic Xcode layout - 1 day    
- [x] Set up Parse - 1 day

##Week of July 20
- [x] Create ability to take pics and put them on the today's pics tab - 2 days
- [x] Get all the pics from parse and put them in the today's pics tab - 2 days 

##Week of July 27
- [x] Fix app crashing whenever there is no challenge in Parse
- [x] Error handling when camera is unavailable
- [x] Display the challenge and then update everyday - 3 days
- [x] Add pointer challenge to photo when uploaded
- [ ] Research voting methods
- [ ] implement ability to vote for pics - 2 days

##Week of August 3
- [x] Implement ability to flag posts as inappropriate - 3 days  
- [ ] Add notifications to remind users to log on, take photos, etc and to notify of vote status every x hours - 2 days

##Week of August 10
- [ ] Add notifications to remind users to log on, take photos, etc and to notify of own pic's vote status every x hours (cont) - 1 day

##August 15: Demo Day