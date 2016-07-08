## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
This app allows the user to create and store useful information through pictures. Additionally, it sets a reminder for the user if they want one. 

#### Audience
Every age, mainly high schoolers and above

#### Experience
As a student I want to be able to take pictures of my homework and instantly add them to my schedule so that I won't forget important tasks such as homework.

As a parent I want to be able to take pictures and get reminders on important things like to buy a certain product for my child, and I would like to send pictures like shopping lists to my children so that it will be easier to handle the responsibility of being a parent.

As a normal user, I would like to have access to all my reminders whenever I want and to be able to contact others so that I can stay on track and focus on what I need to do without having to be constantly in thought about a certain chore.

As a power user, I would like to be able to send extremely detailed reminders of what should be done or what I am going to do to others so that it will be easier to communicate and keep track of what I've done.
[Back to top ^](#)

---

### Technical

#### Screens
Login: goes to picture screen after user login

Picture: Front facing camera at the beginning and if a picture is taken it goes to the new reminder/edit reminder screen. If swipe right go to messages, if swipe left go to picture/reminder list.

New Reminder Screen/Edit Reminder Screen: Allows user to select an image to edit(or just to make the new one from the camera) and add notes, people to whom the photos are sent, time of reminder, type of reminder, quick summary/name of note.

Messages Screen: List of friends to whom personal reminders can be sent. Add friend button to go to add friend screen.

Add friend screen: Searchbar for friends, like Makestagram.

#### External services
Server API? Not specified yet.
CoreImage


#### Views, View Controllers, and other Classes
* Views
Messages View
Camera View
Login View
Friends View
Reminders View
* View Controllers
  CameraViewController
MessagesViewController
RemindersViewController
LoginViewController
FriendsViewController
* Other Classes
Photohelper

#### Data models
User
Reminder
Friend


[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]
Milestones:




#### Week 1
_planing your app_
* Draw out the app and each page interface.
* Create Storyboard, classes, and Parse Data models
* Implement necessary API's to get started.
#### Week 2
_finishing a usable build_
* Create viewController logic, buttons, toolbars, and anything else necessary for basic transportation throughout the app.
* Create parse server with the data models necessary to get started
#### Week 3
* Create feature of making a reminder using a camera
* Create feature of adding friends 
* Create features of sending data/reminders inbetween friends.

#### Week 4
* Create features key to the camera, such as focusing, zooming, adding noteboxes, etc.
* Create features inbetween friends, make groups, etc

#### Week 5
_starting the polish_
* Polish UI
* User Testing

[Back to top ^](#)