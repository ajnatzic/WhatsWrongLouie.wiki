# Abstract
What’s Wrong with the Lakers is a web application designed to educate injury evaluation to aspiring Athletic Trainers. The purpose of the application is to teach students what to do when a medical situation occurs in a fun, gamified way. Professors will enter custom scenarios into the application that the students will then solve for virtual athletes. The students must apply the training received in their classes to heal their virtual athletes. This project was developed using a MongoDB database with Mongoose schemas, with support from the React framework and Bootstrap libraries for the user interface. In addition, Adobe Illustrator and SVGator is used for animations.

# Introduction
Due to an unfinished product this is the projected idea of the project: The web application is currently designed to be used by the instructors and students in an introductory Athletic Training course at Grand Valley State University. Students in the course could go to the hosted website and log into the React based application using their GVSU/Google email accounts. Upon logging in, the Google account data is passed to the MongoDB database to see if a player account exists under that google account. If it's the student's first sign in, a new player account is created and saved in the database. If a returning player is logging in, then their associated game data (athlete roster, ongoing scenarios, and reference notes) will be available to continue using from the database. Students within the application are the players or "standard users". They will have access to the player UI where they can experience the game loop and practice evaluating injuries. Instructors within the application act as "super users". They will have access to a the player UI, along with a different UI where they can create new scenarios, edit existing scenarios, and check the progress of their students. 

Players will follow a game loop where they can create a roster of customized athletes who will experience injuries in various scenarios. Using their knowledge from the Athletic Training course, the players will evaluate the athletes' injuries to the best of their abilities by completing a series of minigames that follow the HOPRS injury evaluation method. After completing the minigames and evaluating the injuries, the players can select the best treatment for the athlete and complete the scenarios. Each minigame in the series will follow one portion of the HOPRS injury evaluation method: History, Observation, Palpations, Range of Motion, and Special Treatment. As players progress through the minigames, they will receive feedback that will tell them whether they are currently correct in their evaluations or not. Players can redo each minigame if they are unsure of their initial answers. 

# MERN Architecture Overview
One of the main elements of this project was having the application be easily accessible from any device with a internet browser. This web application needed to accept user data from a web based framework so that it could be stored, displayed, or compared with prestored game data. The MERN stack fit the criteria needed and made most if not all aspects of the project feasible. The web application can  be divided into two main parts: The back-end server and the front-end web client. The diagram below symbolizes the stack in our project. 

![Architecture Diagram](https://github.com/ajnatzic/WhatsWrongLouie/blob/bug/Sprint%204%20Architecture.PNG)
## Node.js Server 

Our web server was developed using Node.js and provides data processing, user authentication and creation using Google Sign-In, interaction with the MongoDB database with CRUD operations, and hosts routing files for the Express.js REST API. The server is made up of a handful of controllers that each define various Express.js REST API routes for the main elements of the application. These core elements are: Super Users, Players, Athletes, Scenarios, and Game Data. These routes are used for storing data to and retrieving data from the database using MongoDB’s Mongoose ORM and use Node.js schema files to enforce consistent data objects. The Express API handles all interaction between the server and the React application using HTTP requests to push or pull data to and from the database. 

## React Front-end Application

The front-end components of the web application are developed using Node.Js and React. React allows data to be injected dynamically into html templates and filtered based on existing functions. The front-end application is designed as a two page site. One page is the student side and the other side is the professor side. Both use a main function that navigates to other components. These components can be used interchangeably within other functions. React functions and components handle the navigation through the app while keeping it all on one page. The front end uses data from MongoDB to exchange information back and forth using fetch and post data. When the data is received it is translated into information for both sides using React components. Each page also holds its own information so that it can change on the fly without having to call the database for information. For example, switching from one view to another view does not always require a database call, it sometimes is just a context switch within the program. The application also uses a variety of different pre-existing libraries to make functionality easier to implement.

## UI Design
The UI design philosophy for the superuser front-end was to make it look and feel as simple as possible for an instructor to input scenarios for the database. To accomplish this, we created the superuser front-end with a menu system that allows the instructor to easily access each function of the application when creating or managing scenarios. For the user front-end, we created a page that starts the student off at a home screen, and then from there, the student can access each subsequent screen through state changes. The UI was developed using bootstrap to have consistent styling across both UIs. 

## Database Implementation
User data and game data are stored within a MongoDB Atlas cloud-based database. This database instance is only currently used locally for development via its remote url. The database is composed of 5 primary collections. The Super User collection will house user data for instructors that can oversee and maintain game data for the scenarios, and user data for their students. The Players collection will house user data for the students that will primarily use the application to play the minigames and refine their injury evaluation skill. Players are linked to a Super User/Instructor using an ID variable in the collection. the Athletes Collection will house data for the player-made custom athletes, and are linked to players using an Identification variable. The Scenario collection will house data for the Super User made injury scenarios that players will play through. When an athlete becomes injured, they will have a scenario identification variable linked to them which in turn will have a specific injury scenario tied to that athlete for the player to resolve. Finally, the Game Data collection will house a variety data that isn't exclusively used to create a scenario. Data that applies to this are types of injuries that will be used to create scenarios and data that will be used to populate the minigames in the game loop. The Mongoose ORM (object relational mapping) library is used within the Node.js controller scripts to make querying and modifying database content easier and simpler. Below are the Schemas for each collection.

### Athlete Schema
![](https://github.com/ajnatzic/WhatsWrongLouie/blob/master/Database%20Schema/Athlete%20Schema.PNG)
### Game Data Schema
![](https://github.com/ajnatzic/WhatsWrongLouie/blob/master/Database%20Schema/GameData%20Schema.PNG)
### Player Schema
![](https://github.com/ajnatzic/WhatsWrongLouie/blob/master/Database%20Schema/Player%20Schema.PNG)
### Scenario Schema
![](https://github.com/ajnatzic/WhatsWrongLouie/blob/master/Database%20Schema/Scenario%20Schema.PNG)
### Super User Schema
![](https://github.com/ajnatzic/WhatsWrongLouie/blob/master/Database%20Schema/Super%20User%20Schema.PNG)

# Repository Organization and Management

# Primary Research
The team spent a lot of time researching because no one on the team had ever designed a game from scratch. The main categories of research was learning React, MongoDB and how the game loop would be implemented.
## React Research
All the team members participated in some form of research of Reach. Some team members were learning how to use React for the first time while other were refamiliarizing themselves with the material. This included everything from watching tutorials online to reading documentation to reading libraires the team wanted to use for the project. Dillon had to research how to create effective forms and tables that would be easily sortable. 
## MongoDB Implementation
## Mini-game
Implementing the mini-games using React and MongoDB was different than other research. The team had to learn more about Athletic Training and what goes into their curriculum. The team had to learn the HOPRS method, different forms of range of motion tests and how treatment works exactly. This expert knowledge was required to implement the games properly. This is  how the decision to have a professor side of the application was made because it would be impossible for a programmer to design every aspect of scenarios. Dillon began researching and developing scalable vector graphs that looked like athlete avatars that could be posable, customizable and animatable. SVGs have a mailable property that makes them animatable with html if they are given the proper directions.

# Areas of Technical Growth

## Dillon Viilo
Dillon was the only one on the team that came in with React experience and web design experience. Because Dillon already had experience with MongoDB and React, Tyler wanted to work on back end and AJ wanted to do front end, Dillon saw his opportunity to learn higher level React components and implement them. Dillon was able to experiment with different React components while designing some of his own. Through discussions with Tyler, Dillon was able to create forms that would best fit his need with communication with the database. Dillon also had to go more in depth with database design and had to make it so it can be explained to the rest of the team and the class. During this process, he also learned how to create and animate scalable vector graphs (SVGs) which is something he did not get a chance to do through his college education.

## AJ Natzic

## Tyler Hay
Before the semester, Tyler had little to no experience in web development or full-stack development in general. He used this project as an opportunity to self-teach himself both of these topics in order to complete tasks necessary for the project. Tyler had the opportunity to create the project's back-end server using NodeJS, work with his team members on front-end tasks in React, learn how to use HTTP requests to get and post data to and from the database using NodeJS, and created schema objects to enforce consistent data formats within the database. All in all, Tyler has experienced technical growth in every region of the project's stack and will continue to use this newfound knowledge in his newly accepted position as an associate software developer.

# Software Engineering Code of Ethics and Professional Practice

# Teamwork Reflection
The team met with each other and the sponsor weekly, sometime bi-weekly. Because of the frequent communications, the team was able to communicate with each other every week what they were working on. The team used Slack, Discord and Zoom to facilitate all the communications. However, because the project had three distinct sections to work among three teammates, it was easy for us to focus on our own section. This had its own pros and cons. Because Tyler worked the backend, he communicated with AJ and Dillon the most. Because of this, AJ and Dillon rarely interacted. Morale also needs to be mentioned as the pandemic and election happening at the same time during the semester created distractions to the team’s concentration and communications. The team used Harvest to track our hours as we did the project.

# Conclusion

## Major Challenges Encountered

## Future Work
Once the team realized they were not able to complete the project on time, they proceeded to focus all their attention on transferring the project to another team. This required that the foundation of the project be priority until the end. Because of this, the next team will need to complete the mini games using the foundation that we provided. It is important for the next team to realize that the mini-games need to be designed in mind that the professors have to customize new scenarios. The 6 mini-games they need to design are one for each of the HOPRS method and a treatment minigame. Of these mini-games, only 3 or 4 of them require more time and effort than others. This goes into more depth in the transfer document. This application is currently being designed for the beginner course. Once the mini-games are designed, the team can move onto how this would be used in a more casual or higher level mode. 

## Words of Wisdom 
Honesty is the best policy. Always be honest with your team, your sponsors and yourself. If you are struggling with something, swallow your pride and ask for help. If you have a question about the project, ask the professor or the sponsor sooner than later. If you need to spend time researching something, let the team know. Its better to spend time researching than spinning your wheels and getting nothing done. Be careful of the sum-cost fallacy, if something needs to be let go to make sure the project gets done, drop it sooner than later. You can always come back later to it if possible, but you can’t get back time that you lost. Some technical advice would be to read the React documentation and watch a tutorial online. Even if you’re seasoned in React, it doesn’t hurt to brush up on your skills. There are plenty of amazing tutorials online that can help pros and novices alike. It would be suggested to watch this with your team as well so that everyone is on the same page.

Make the most out of the Feasibility Study in the beginning of the semester. There was a lot more time spent researching than anticipated because we lacked experience in most places within the stack. Use that time efficiently to find your role in the group, write out code for ideas to see if it would be feasible in the project, and study the transfer document and past progress this team has achieved. There may be ideas we have designed that could be better with fresh eyes and more experience. 



