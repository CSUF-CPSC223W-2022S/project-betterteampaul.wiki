# Week 1 - Pre-planning
## Project Title: To-Do List App
Authors:
Ricardo Granados  (ricardog2002@csu.fullerton.edu)

Guillian Daguplo(gdaguplo@csu.fullerton.edu)

Alexander Zavaleta(A_zavaleta@csu.fullerton.edu)

Alejandro Ramos (alejandroramosh27@csu.fullerton.edu)

## Background and motivation
The transition from online to in person classes has been a hectic process for many students. Especially if it’s their first time being on campus! It can be hard to keep track of due dates for assignments while worrying about the daily commute. Some students have it harder, with responsibilities outside of school which makes it difficult to keep track of coursework. Other students have a difficult time finding their classes on campus, especially if it is their first time on campus.

## Summary
With this app we want to ensure the students at CSUF know their way around the campus, while giving them a reliable way to keep track of relevant coursework. Our hope as a team is that this application will make the transition to in person classes less stressful. 

## Features
1. Notifications - The notification feature will push messages to the user prior to when an task is due to let them know that they need to complete that assignment 

2. Calendar view - displays a calendar that shows your assignments on the day when it’s due.

3. To do list  - This will display a page listing all the assignments due on a given date when that date is clicked.

## Progress

###Check-in 2
#### Developer 1 name: Ricardo Granados
For this project check in, I modified one of my previous functions. Previously my selectMessage() function would just pick a random message from an array of messages. I made one specific message a little harder to get than the others just to make the app a little more fun. I also created an array that contains string values which represent the users upcoming assignments. I created another function that would concatenate the assignment to the push message. I also added a button that will display the full notification with the message, and the assignment due. I encountered some signing and capabilities issues with xcode, and I also had a problem with the notification displaying text off screen.
 
#### Todo list:
I want to fix my notification to where it only displays text on screen
I want to add a feature where users have the option to turn notifications on and off

 
#### Developer 2 Guillian:
As part of my changes for project check-in 2, I added a more concrete structure that contains the properties and methods for each Assignment. Each assignment will always have a name and due date, but the assignmentDetails and assignmentLink will be optional. For each assignment, users will be able to retrieve any information about the assignment through getters. While working on my updates I ran into a few problems, I was unable to connect the UITableView to a list of assignments that is displays each assignment and didn’t include actions for the buttons to perform when they are presesd. However I did connect each object to the view controller.

#### Todo list:
Connect the UITableView with a list of Assignment objects to be able to display assignments
Add a method to be able to edit assignments and add/remove assignments off the to-do list.
Need to be able to grab user input using buttons and entries so create a UI that collects that information.
Need to add setters for assignment properties.. 

#### Developer 3 name: Alexander Zavaleta
What I did in this lab is create a struct and then put into the phone a date picker. The issues I had during this project is the view controller. For some reason It was giving me an error about one of the buttons I added. I came to realize that I forgot to connect it to the functions. I added a date pick so that the user can input the date they want and then the calendar will pop up. 

#### Todo list:
Next time I will try to get user input and try to input that user input into the structs that I have.
Also I want to explore what xcode can do.
 
#### Developer 4 name: Alejandro Ramos 
Changes: 
I copied pasted the format on the bottom of the page do it down there under check-in 3
- added password and e-mail validator, trying to use regex
- added unit tests to check an example of an e-mail and password
- added a labels on the user interface to get an idea of how login page will start appearing
Issues: 
- signing capabilities warning
Solutions:
 - it compiles, but the warning is still there
 
#### Todo list:
plan to giver user an error message for wrong e-mail and password
add designs for User Interface
try putting a user input button for user to type in
 
###Check-in 3
#### Ricardo Granados:
For this project check in I fixed the wrap around issue with the notification text. Before the notification would go off screen, and sometimes part of the message would get off. Now the entire message stays on screen. I also added a second screen to act as the notification settings. Users are now able to turn the notification settings on and off, so that they can choose if they get notifications or not. By default I have notifications on. I had difficulty with keeping the notification setting to be whatever the user last left the setting on. When the user would load the notification settings page, the notifications would always be turned off instead of the last state the user left it in. I also had a problem with the program unwrapping a nil value from on of the UILabels. However, I fixed the problem by creating a new class that inherits the UIViewController class.
 
#### Todo list:
1. Currently I have notifications set up to be displayed when the user presses a button. I want to change it to where notifications are instead displayed under a certain circumstance, like when a date is approaching
2. Currently I have placeholder assignments that will be displayed in the notification message to the user.  I want to change that to where the message displays assignments/events that are planned by the user instead

#### Developer 2 name: Guillian Daguplo
As part of project check-in 3, I created a more fleshed out UI for the to-do list part of the assignment, I added a date picker which will select all assignments due by the selected date and display it in the table view. I also created a new assignment button that will migrate to a separate view which will collect Assignment information and store it inside a user’s Assignment list. My main focus for the next project check in will be to connect a list to the table view which will display each cell with the correct details on each assignment. I also aim to create a method to edit an existing assignment allowing to mutate any of the properties; as well as deleting the entire assignment
 
#### Todo list:
* Need to be able to add assignments to a list after a user presses the ‘+’ button.
* Need to improve the structure to search for assignments by due date.
* Need to display a list of assignment with custom cell views, each cell should contain the assignment, the due date, and its status.
 
 
#### Developer 3 name: Alexander Zavaleta
Describe the changes made to your code since the last check-in. List any issues you encountered while you were building your application and solutions if you already solved them. Document any design changes or modifications in the features of your project and provide the reasons behind the change.
So for this project check in I created a little box where the user can input the date with a bit of code. The user chooses a date and then it will display the date that they picked. I also stored that information in a struct.  Some issues I encountered was that I could not make the user input anything. For the longest time the information was not displaying. Later I found out that I forgot to add a little bit of code into the program. Also the date that the user displays is red.
 
#### Todo list:
1. Describe what you plan to accomplish by the next code checkin. You can check the milestone list for reference.
For my next project cheek in I will likely try to implement how to make dates an available property in the assignment class. As well as get and set them.
 
#### Developer 4 name: Alejandro Ramos
For project check-in 3, I decided to make an alert property that gives the user an alert that they gave no email or password if they try to log in without one, so that way they try to put something in. I also made a brand new user interface for the email and password, so that the user has something to type in. I encountered issues with the launch screen not appearing due to me trying to use a different storyboard that was not the main storyboard. 

#### Todo list:
I plan to allow trying to make the user enter the app next to see what it has to offer
I want to try working on the navigation bar to switch between different pages of the app

###Check in 4
#### Developer 1 name: Ricardo Granados 
For this project check-in we all merged our code together. We struggled a lot when it came to the merging because conflictions kept coming up preventing us from merging. However, we managed to figure out the merging so we have access to each other’s screens now. I also added another view controller. In this view controller users will be able to see all of their past notifications, in case they want to look back on any old assignments. I’m still struggling a bit with trying to figure out how to work with the notifications class built into swift.
 
#### Todo list:
I plan on refactoring my page that displays old notifications to look more organized
I plan on finding a way to send pop up notifications to the user.

#### Developer 2 name: Guillian Daguplo
As part of project check-in 4, I refactored my ViewControllers to be able to properly display the other features of the app, including the Settings Tab and Login Page. Most of the work for this check-in focused on merging the working prototype onto the main branch along with the other features. My main focus for the next check-in is to create connect data between different view controllers and add new assignments to the assignments list from a different view controller.
 
#### Todo list:
* Be able to create an assignment using the '+' feature.
* be able to pass data between view controllers so new assignments can be added.
* display newly created assignments onto the table view.

#### Developer 3 name: Alexander Zavaleta
For project check in 5 I want to start to make and understand the date objects because of how difficult it is to implement them. I have read and watch some videos and it is hard to master them so i want to get a better grasp of them. I also want to touch up my page and see how and what I can improve. I am still trying to understand the date object but with more practice I think I can understand it.
### Todo List:
*I plan to touch up my calendar page a bit
*I want to go more in depth on objects.

#### Developer 4 name: Alejandro Ramos
For project check-in 4, I got to merge my login page into main, so everyone else could start from there and go into their own storyboards. I got to also create a new storybaord page called the sign up page. This page will be used for new users that want to create an account for the app. Once created they will be lead to the app.
 
#### Todo list:
I plan to try to merge my sign up page into main for use soon

**Check-in 5**

### Developer 1: Ricardo Granados
For this project I managed to send notifications to the user’s phone when they’re not on the app. Once they log on to my notification display page, after 5 seconds they’ll get a notification about upcoming assignments. I’ve also managed to populate a table view with all of the past notification a user has received. Any notifications that were sent beforehand are saved and they can check it whenever. It was a little difficult figuring how to save my data to a table view, because each time I loaded into that screen the previous data would be lost. However I managed to fix it using an array to store the data that populates the table view.

### To Do List:
For the final project check in I will change the notifications to display the due an assignment is due rather than after 5 seconds that notifications are created. I’ve mainly had it set to be 5 seconds after the notification request were created because I wanted to test to see if my notifications actually showed up, so for the next one I’ll change it to where they pop up at the appropriate time.

#### Developer 3 name: Alejandro Ramos 
For project check-in 5, I added a new structure for the sign up page which takes into account if password and the re-enter password match up with each other and if they do not match then an error message is given. I also added user authentication for the login page to make sure the user’s login and password are valid to go to the app. If they don’t match then an error message is also given. 

### Todo List:
Review the code and make any last minute changes.

#### Developer 4 name: Alexander Zavaleta
For project check-in 5, I added images to try to make the app more friendly and make the user know what to press in order to not get confused. I also added test to tell the user what to do that way the user can know for sure what they have to do.

### Todo List:
Review the codes and make any last minute changes.

Final Check in
### Developer 1: Ricardo Granados
For this project check in I made a simple to change to my notifications. Instead of displaying them 5 seconds after they are created, I have them displayed on the dates when notifications are due. I stored the assignments inside of the array, and using those the dates inside the assignment items, I created a notification request for each of those assignments and scheduled them to send on the corresponding date.
 
### Developer 2: Guillian Daguplo
For this final check in I implemented filtering by date and update my structure to provide Ricardo with the list of unsortedAssignments. I also prevented the list using to display due assignments from being reinitialized with deleted instances so that one an assignment is deleted, it is deleted forever.
A lot of future features can be implemented, my to-do list isn’t perfect. If our group were to pick up this project again I could look to implementing a more efficient data structure to store and keep track of assignments. I can also allow users to edit assignments but overall it is a good prototype.
 
### Developer 3 name: Alexander Zavaleta
For this last project I just added images and check to make sure that everything in my end works fine. I had a little bit of trouble uploading an image but I got it to work in the end and it was not that bad to implement.

### Todo List:
Make sure everything works fine

### Developer 4: Alejandro Ramos
I completed my feature during the 5th project check in, so for this one I just went through my code and double checked my features to make sure everything worked.




