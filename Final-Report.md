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
The UI design philosophy for the superuser front-end was to make it look and feel as simple as possible for an instructor to input scenarios for the database. To accomplish this, we created the superuser front-end with a menu system that allows the instructor to easily access each function of the application when creating or managing scenarios. For the user front-end, we created a page that starts the student off at a home screen, and then from there, the student can access each subsequent screen through state changes. The UI was developed using bootstrap to have consistent styling across both UIs. The UI is also featured with a Google Sign-In button in the settings menu, where Users and Supers alike can sign in with their GVSU email accounts to save and retrieve their data.

### Super User Interface
![](https://github.com/ajnatzic/WhatsWrongLouie/blob/master/Front%20End/superuser.PNG)
### Player Interface
![](https://github.com/ajnatzic/WhatsWrongLouie/blob/master/Front%20End/user.PNG)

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
This project is hosted on a public GitHub repository that was split up into six different branches to keep track of our progress. In practice however, we found that we mainly used the master, dev, and bug branch. The master branch houses all the final deliverables and the latest code that works on everyone’s machine. The dev branch acted as a staging branch for the master branch. And the bug branch acted as a branch where anyone could push to, even if the code was buggy. We also used the ZenHub board to set deadlines for ourselves and we organized our thoughts on GitHub issues. We based our repository file structure on the default @create-react-app directory structure. With all React files going into the my-app/src directory and all the backend files going into the my-app/backend folder. The @create-react-app directory structure allows us to give the next team some flexibility regarding how they will host the application down the line. 


# Primary Research
The team spent a lot of time researching because no one on the team had ever designed a game from scratch. The main categories of research was learning React, MongoDB and how the game loop would be implemented.
## React Research
All the team members participated in some form of research of React. Some team members were learning how to use React for the first time while other were refamiliarizing themselves with the material. This included everything from watching tutorials online to reading documentation to reading libraries the team wanted to use for the project. Dillon had to research how to create effective forms and tables that would be easily sortable. Tyler worked with Dillon and AJ on creating forms, and learned how to make HTTP requests so he can establish communication between the front-end and the web server for database interaction. 
## MongoDB Implementation
One main question we asked ourselves is "Where are going to affordably store the application data?" Dillon quickly referred us to MongoDB Atlas, a cloud-based database that has a free storage limit. This was perfect for development because it doesn't rely on the data being store on a local machine and it's fairly simple to set up and use. Tyler was tasked with creating the back-end web server, so naturally he had to figure out how to connect the server to the database. Thankfully with the help of a tutorial video, it was easy as generating a URI link for the server to use, and creating an admin account within the database that the server could log in as to modify and retrieve data. Tyler also had to research CRUD operations so that back-end could efficiently push, pull and edit data by communicating with the database. 
## Mini-game
Implementing the mini-games using React and MongoDB was different than other research. The team had to learn more about Athletic Training and what goes into their curriculum. The team had to learn the HOPRS method, different forms of range of motion tests and how treatment works exactly. This expert knowledge was required to implement the games properly. This is  how the decision to have a professor side of the application was made because it would be impossible for a programmer to design every aspect of scenarios. Dillon began researching and developing scalable vector graphs that looked like athlete avatars that could be posable, customizable and animatable. SVGs have a mailable property that makes them animatable with html if they are given the proper directions.

# Areas of Technical Growth

## Dillon Viilo
Dillon was the only one on the team that came in with React experience and web design experience. Because Dillon already had experience with MongoDB and React, Tyler wanted to work on back end and AJ wanted to do front end, Dillon saw his opportunity to learn higher level React components and implement them. Dillon was able to experiment with different React components while designing some of his own. Through discussions with Tyler, Dillon was able to create forms that would best fit his need with communication with the database. Dillon also had to go more in depth with database design and had to make it so it can be explained to the rest of the team and the class. During this process, he also learned how to create and animate scalable vector graphs (SVGs) which is something he did not get a chance to do through his college education.

## AJ Natzic
Since AJ had never used bootstrap or React before while designing his websites, he decided to take this project as an opportunity to learn these technologies and to develop the front-end of the application to look as good on a phone screen as possible. AJ learned how to encapsulate parts of the project into React components, as well as create a pleasing user interface using bootstrap. In addition to this, AJ also learned how to manage the git repository by undoing changes that had been done to a specific branch if needed and resolving merge conflicts in the repository. 

## Tyler Hay
Before the semester, Tyler had little to no experience in web development or full-stack development in general. He used this project as an opportunity to self-teach himself both of these topics in order to complete tasks necessary for the project. Tyler had the opportunity to create the project's back-end server using NodeJS, work with his team members on front-end tasks in React, learn how to use HTTP requests to get and post data to and from the database using NodeJS, and created schema objects to enforce consistent data formats within the database. All in all, Tyler has experienced technical growth in every region of the project's stack and will continue to use this newfound knowledge in his newly accepted position as an associate software developer.

# Software Engineering Code of Ethics and Professional Practice

**1.01. Accept full responsibility for their own work.**

 - We were able to ensure that everyone on the team had accepted full responsibility for their own work by reporting what we did in each sprint report. In addition, changes that were pushed to each branch can be easily seen in each commit. 

**1.03. Approve software only if they have a well-founded belief that it is safe, meets specifications, passes appropriate tests, and does not diminish the quality of life, diminish privacy or harm the environment. The ultimate effect of the work should be to the public good.**

 - Each team member pushed what they believed to be the best implementation of each feature. In addition, if a feature that was pushed was found not to be up to specifications, the feature was undone from the repository. 

**1.07. Consider issues of physical disabilities, allocation of resources, economic disadvantage, and other factors that can diminish access to the benefits of the software.**

 - After numerous meetings with our sponsors, we determined that the best way for this application to be developed would be through a web application. Most students can access the application through their smartphone, or if they do not have a smartphone available to them, a university computer on campus. Professors also have access to university computers to access the superuser side of the application. 

**1.08. Be encouraged to volunteer professional skills to good causes and contribute to public education concerning the discipline.**
 
 - Through this application, we attempted to educate athletic training students using material that matches as closely to the material learned in class as possible. We realized that in order to test students on their knowledge and contribute to their education in the best way possible, experts would have to input their own custom scenarios.
	
**3.02. Ensure proper and achievable goals and objectives for any project on which we work or propose.**
 - Throughout the project, we set goals for ourselves to finish each of our own features of the project. When these goals were not met, we scaled back and attempted to implement features based on what we believed we could implement. 

**3.07. Strive to fully understand the specifications for software on which we work.**
 - Each team member made sure to fully research the part of the application that they were working on. By attending sprint meetings with the sponsors and researching on our own time, we were able to understand the specifications of the software.

**3.12. Work to develop software and related documents that respect the privacy of those who will be affected by that software.**
 - For this application, we used Google Sign-In to extract relevant information that would be needed to register the student on our database. We made sure to only take the bare minimum user information that we would need for the database registration (name and email).

**3.13. Be careful to use only accurate data derived by ethical and lawful means, and use it only in ways properly authorized**
 - By using Google Sign-In, we felt that this would be the most ethical and accurate way to obtain the information that we needed in order to register the student/professor. 

**8.08. Professional Software Engineers should not influence others to undertake any action that involves a breach of this Code.**
 - We found that this part of the code of ethics easy to follow, as none of us tried to influence each other into breaking any part of the code. 

**8.09. Recognize that personal violations of this Code are inconsistent with being a professional software engineer.**
 - The team realizes that violating any of these principles it is inconsistent with being a professional software engineer. This was made clear from the beginning when we noted this principle in the prospectus.


# Teamwork Reflection
The team met with each other and the sponsor weekly, sometime bi-weekly. Because of the frequent communications, the team was able to communicate with each other every week what they were working on. The team used Slack, Discord and Zoom to facilitate all the communications. However, because the project had three distinct sections to work among three teammates, it was easy for us to focus on our own section. This had its own pros and cons. Because Tyler worked the backend, he communicated with AJ and Dillon the most. Because of this, AJ and Dillon rarely interacted. Morale also needs to be mentioned as the pandemic and election happening at the same time during the semester created distractions to the team’s concentration and communications. The team used Harvest to track our hours as we did the project.

# Conclusion
Though the project is incomplete, our team was able to primarily develop the foundation of a web-based application that will be used by our peers at Grand Valley State University. We have developed the application to be web-based and low-resource consuming so that it is easy to access using any device with a web browser. Using Google Sign-In, we implemented a Google Sign-In feature so that students and instructors can easily log into the application and play. We developed a web-server that successfully connects to the MongoDB Atlas cloud-based database and communicates with the database to move and modify data for the application. The React based front end is designed for instructors to easily create and store new injury scenarios in the database that students can try out in the minigame loop. The project is currently best seen as a proof of concept and a solid foundation for what an educational application could be comprised of. The development and implementation of the minigames in the application is needed to complete the remaining features necessary for a full working prototype.

## Major Challenges Encountered
The team face many challenges in the early development due to lack of experience with the stack and inefficient use of the Feasibility Study. Due to this reasoning, a lot of time was primarily spent researching and self-teaching components of the stack to create the basic functionality of the application. While this meant less time developing code, it did provide all of us with more insight and knowledge of what it takes to make a fully developed web application. 

For AJ, the biggest challenge was learning React and getting it to work with other components of the application such as bootstrap, the Google Sign-In API, etc. Poor organization of the athlete screen main file caused AJ to have to refactor the front-end multiple times in order for state changes and the mini-game flow to work. Despite this, AJ was still able to produce a front-end using bootstrap that resembles the designs created by Dillon and he hopes that some of the components created can be used by the next team in order to accelerate development on the mini-games section for students.

For Tyler, one of his major challenges was using HTTP Requests and CRUD operations correctly. Since he was tasked with working on the back-end web server, this meant he had to find a way to get the full stack communicating with each other so data could be moved and used. Getting data from the database was easy, but figuring out how to make that data usable and displayable in the front of the application was confusing. He learned that the data from the database comes in a JSON format, and had to spend time learning how to properly access and make that data usable within Node.js. All of this gave Tyler experience in every component of the MERN stack and allowed him to under stand full-stack development through an immersive experience.

For Dillon, the biggest challenge for him was designing the game within the sponsors parameters. Its not that designing the game itself would be difficult, but the challenge was creating a work schedule to get all the objectives done within the given time frame. Dillon had many meetings with the sponsor and his team to determine how each game would be designed and the time frame it would take. Unfortunately, most of the time the team had to focus on foundational design rather than mini-game design. Dillon also had a challenge with designing mini games and learning all the different libraries that could help with these games. He reads tons of documentation and experimented with different libraries. However, most of that effort was not seen as some libraries were too robust and slowed down the system or were too hard to use for the user without CS knowledge. This resulted in lost hours due to research.

## Future Work
Once the team realized they were not able to complete the project on time, they proceeded to focus all their attention on transferring the project to another team. This required that the foundation of the project be priority until the end. Because of this, the next team will need to complete the mini games using the foundation that we provided. It is important for the next team to realize that the mini-games need to be designed in mind that the professors have to customize new scenarios. The 6 mini-games they need to design are one for each of the HOPRS method and a treatment minigame. Of these mini-games, only 3 or 4 of them require more time and effort than others. This goes into more depth in the transfer document. This application is currently being designed for the beginner course. Once the mini-games are designed, the team can move onto how this would be used in a more casual or higher level mode. 

## Words of Wisdom 
Honesty is the best policy. Always be honest with your team, your sponsors and yourself. If you are struggling with something, swallow your pride and ask for help. If you have a question about the project, ask the professor or the sponsor sooner than later. If you need to spend time researching something, let the team know. Its better to spend time researching than spinning your wheels and getting nothing done. Be careful of the sum-cost fallacy, if something needs to be let go to make sure the project gets done, drop it sooner than later. You can always come back later to it if possible, but you can’t get back time that you lost. Some technical advice would be to read the React documentation and watch a tutorial online. Even if you’re seasoned in React, it doesn’t hurt to brush up on your skills. There are plenty of amazing tutorials online that can help pros and novices alike. It would be suggested to watch this with your team as well so that everyone is on the same page.

Make the most out of the Feasibility Study in the beginning of the semester. There was a lot more time spent researching than anticipated because we lacked experience in most places within the stack. Use that time efficiently to find your role in the group, write out code for ideas to see if it would be feasible in the project, and study the transfer document and past progress this team has achieved. There may be ideas we have designed that could be better with fresh eyes and more experience. 



