# Sprint 2 Report
Prepared By: Tyler Hay, Dillon Viilo, AJ Natzic

## Intended Progress
The GV Athletic Training team's second sprint was much more frontloaded compared to the first. Our intended progress of this sprint was start creating the front end for the Super User side of the application, which would allow Super Users (professors) to manually input and customize scenarios in the application. Another goal of the sprint was to begin creating the normal user front end so that we could begin testing inputs such as signing in using Google accounts and creating new athletes. Lastly we had the goal of connecting the full stack to make sure we could have a secure connection to the database, and allow for user input to be stored in the database. 

## Progress Reflection
Tyler had to put in some hours continuing to learn Node JS, along with restructuring the MongoDB implementation to work with Mongoose, a MongoDB tool that helps link front end interaction with database storage. Thankfully he has figured out how to connect the full stack to make sure we can get user input to the database, and vice versa. Using the techniques implemented for creating a athlete and storing it in the athlete collection in the database, Tyler is confident that he will be able to implement similar functionality for the rest of the database to ensure that data is flowing in and out of the database for the application's needs. Tyler does wish that there was more of the user front end done so that he can work ahead and expand on connecting the front end to the back end, but doesn't blame anyone for this due to midterm week lining up with the end of the Sprint. 

Dillon spent all of his time learning and using React and Bootstrap to create a front end for the Super User side and creating the test database. While half of the time was implementing React to make a interactive website for the professors to use,  the other half was learning React by reading documentation in both React and Bootstrap. The second sprint may have been a over-ambitious as I believe the team may have been overconfident with their familiarity with React and Bootstrap. The rest of my time was filling out the test database, making sure we have a place to store data when we need it. An ER diagram was designed so the team can better understand how the different data structures interact with each other.

AJ implemented Google sign-in on the athlete front-end and created a proof-of-concept athlete creation screen using HTML/Bootstrap. The sponsors seemed to like the simplicity of the athlete screen, so it is likely that we will keep developing the following athlete screens using this bootstrap styling. Also, merge conflicts in the repository were resolved, and the ZenHub board was organized.

## Problems Encountered
For Tyler, there was initially a problem getting MongoDB to play nice with HTML. For security reasons the Athlete Creation HTML wouldn't allow MongoDB to be implemented. HTML throws warnings/errors when a database is potentially exposed in the file. Because of this Tyler had to find a way to separate data gathering and data showing aspects of the stack. Tyler solved this problem by implementing Mongoose. Mongoose is a MongoDB tool that, when paired with Express, helps establish the connection between getting data from the front end and storing that data in the database. Tyler had to restructure the MongoDB functions created in sprint 1 to work with Mongoose, which thankfully didn't take much time. 

Dillon believes that the biggest problems encountered for this sprint was time management. The team worked a decent amount of time on the project but were pulled away by other classes. The other problem was learning React and Bootstrap. When the team first created the sprint, they were under the impression that programming in React would be easier than discovered. This problem should be solved after midterms have passed and the team as a whole has time to dedicate itself to the project. 

AJ did not understand React concepts as well as he thought he did in Sprint 1. As mentioned earlier, AJ created a proof-of-concept athlete creation screen using HTML, and tried to integrate React into the HTML base he created. However, it proved very difficult over the course of sprint 2 to try and keep developing using both of these technologies together. While it is possible, it is not a smart way to develop. Also, as Tyler mentioned earlier, there are security issues involved using HTML and a database. 

## Projected Progress
Tyler thinks the velocity of progress in Sprint 3 will be similar to or better than it was with Sprint 2. Now that Exams and larger deadlines are out of the way for a while, he thinks more effort will be focused on achieving goals in the project. Tyler views Sprint 3 as another larger sprint because of the amount of work that still needs to be done as a whole. Linking as much of the user interface to the Database as early as possible is a big goal Tyler wants to achieve. This way more time can be spent testing interactions and working on the gamification of the application. 

Dillon is ready to put in the hours and get all the code done. The techniques and discoveries made during Sprint 2 will make it much easier to find proper documentation for website design. Sprint 2 turned out to be more of learning curve than expected or planned. With the foundation being laid out, Dillon believes that the next sprint will be important for connecting all the pieces that have been created together. Sprint 3 will be a large sprint as most functionality is still missing on the project.

AJ will develop the front-end of the Athlete side of the project solely in React with the help of Dillon, as planned. Now that AJ understands React concepts more clearly, he believes that he can now confidently work with Dillon to develop the front-end of the Athlete screens. Also, getting Google Sign-In data to work with Tyler's MongoDB database will be a big goal for Sprint 3. 

## Update of Burndown Chart
![Burndown Chart](https://github.com/ajnatzic/WhatsWrongLouie/blob/bug/Sprint2_BDChart.PNG)

As represented by the burndown chart, the first week composed of completing some small issues that made up our basic athlete creation milestone. After that milestone was completed that opened up availability for the team to start working on other issues such as working on connecting the full stack and testing athlete creation and storing athletes in the database.

Issues Modified for Sprint 3:

Issue #23: https://github.com/ajnatzic/WhatsWrongLouie/issues/23 **Athlete Front-end** The Google Sign-In API implementation took longer than expected. This delayed the creation of the athlete front-end screens.

Issues Created for Sprint 3:
- Issue #43: https://github.com/ajnatzic/WhatsWrongLouie/issues/43 All treatment functionality should be implemented, and it should follow the HOPRS method
- Issue #44: https://github.com/ajnatzic/WhatsWrongLouie/issues/44 Finalize medical situations, all medical situations should be implemented into MongoDB at this point



## Teamwork Reflections
Tyler is still confident in his team and trusts that they will continue to pull their weight in regards to the objectives of the sprint. He understands that Midterm week was a busy time for everyone, and doesn't blame his team if certain objectives weren't met. Tyler noticed there was a slight miscommunication between how the front end was going to be created, and plans to encourage more time spent working as a group instead of soloing objectives to prevent hiccups from happening again. 

Dillon would like to see more cohesion in the future of this project. Granted, this sprint was initially designed for each team member to do there own individual work and then for their work to be merged together once the foundation. However, this resulted in confusion and disorganization. However, nothing made will go to waste and can be repurposed. For the next sprint, the team will communicate more about what they are working on and how it will all integrate together.

In the future, AJ will alert the team earlier in the Sprint if he is having issues with parts of the project. AJ understands that since we are a team of 3, it is important to bring up issues that we are having early on. For Sprint 3, AJ will manage his time better and focus more on programming, rather than project management. 

## Conclusion

In conclusion, we overestimated the amount we would be able to do in Sprint 2 due lacking knowledge in areas like React and having midterm week lining up with the second half of the Sprint created some issues. The team plans to make the most of their free time in Sprint 3 to make sure most or all of the user interface is created and linked with the rest of the stack.