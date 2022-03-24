# Project Title: To-Do List App
## Authors:

Ricardo Granados (ricardog2002@csu.fullerton.edu)

Guillian Daguplo(gdaguplo@csu.fullerton.edu)

Alexander Zavaleta(A_zavaleta@csu.fullerton.edu)

Alejandro Ramos (alejandroramosh27@csu.fullerton.edu)

## Background and motivation

The transition from online to in-person classes has been hectic for many students, especially when it's their first time on campus! It can be hard to keep track of due dates for assignments while worrying about the daily commute. Some students have it harder, with responsibilities outside of school, making it challenging to keep track of coursework. Other students have difficulty finding their classes on campus, especially if it is their first time on campus.

## Summary

With this app, we want to ensure the students at CSUF know their way around the campus while giving them a reliable way to keep track of relevant coursework. Our hope as a team is that this application will make the transition to in-person classes less stressful.

## Features
$$ project check-in 2 update

### Notifications (Ricardo)
For this project check-in, I modified one of my previous functions. Previously my selectMessage() function would pick a random message from an array of messages. I made one specific message a little harder to get than the others to make the app a little more fun. I also created an array that contains string values that represent the user's upcoming assignments. I created another function that would concatenate the Assignment to the push message. I also added a button that will display the full notification with the message, and the Assignment due. I encountered some signing and capabilities issues with Xcode, and I also had a problem with the notification displaying text off-screen.
 
Todo list:
* want to fix my notification to where it only displays text on the screen
* want to add a feature where users have the option to turn notifications on and off.


### Calendar View (Alexander)
What I did in this lab is create a struct and then put into the phone a date picker. The issue I had during this project is the view controller. For some reason, It was giving me an error about one of the buttons I added. I came to realize that I forgot to connect it to the functions. I added a date pick so that the user can input the date they want and then the calendar will pop up. 
Todo list:
* Describe what you plan to accomplish by the next code check-in. You can check the milestone list for reference.
* Next time I will try to get user input and try to input that user input into the structs that I have.
Also, I want to explore what Xcode can do.


### Assignments Display (Guillian) 
As part of project check-in 3, I created a more fleshed out UI for the to-do list part of the assignment, I added a date picker which will select all assignments due by the selected date and display it in the table view. I also created a new assignment button that will migrate to a separate view which will collect Assignment information and store it inside a user’s Assignment list. My main focus for the next project check in will be to connect a list to the table view which will display each cell with the correct details on each assignment. I also aim to create a method to edit an existing assignment allowing to mutate any of the properties; as well as deleting the entire assignment

Current focus:
* Connect the UITableView with a list of Assignment objects to be able to display assignments
* Add a method to edit assignments and add/remove assignments off the to-do list.
* Need to grab user input using buttons and entries, so create a UI that collects that information.
* Need to add setters for assignment properties. 


### Login Page (Alejandro)

For project check-in 3, I decided to make an alert property that gives the user an alert that they gave no e-mail or password if they try to log in without one, so that way they try to put something in. I also made a brand new user interface for the e-mail and password so that the user has something to type in. I encountered issues with the launch screen not appearing due to me trying to use a different storyboard that was not the main storyboard. 

#### Todo list:
* I plan to allow trying to make the user enter the app next to see what it has to offer
* I want to try working on the navigation bar to switch between different pages of the app




* create arrays of e-mails and passwords that will work for the login page to proceed into the to-do list and create others that would not work possibly