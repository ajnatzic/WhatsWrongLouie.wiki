# Sprint 2 Report
Prepared By: Tyler Hay, Dillon Viilo, AJ Natzic

## Intended Progress
The GV Athletic Training team's second sprint was much more frontloaded compared to the first. Our intended progress of this sprint was start creating the front end for the Super User side of the application, which would allow Super Users (professors) to manually input and customize scenarios in the application. Another goal of the sprint was to begin creating the normal user front end so that we could begin testing inputs such as signing in using Google accounts and creating new athletes. Lastly we had the goal of connecting the full stack to make sure we could have a secure connection to the database, and allow for user input to be stored in the database. 

## Progress Reflection
Tyler had to put in some hours continuing to learn Node JS, along with restructuring the MongoDB implementation to work with Mongoose, a MongoDB tool that helps link front end interaction with database storage. Thankfully he has figured out how to connect the full stack to make sure we can get user input to the database, and vice versa. Using the techniques implemented for creating a athlete and storing it in the athlete collection in the database, Tyler is confident that he will be able to implement similar functionality for the rest of the database to ensure that data is flowing in and out of the database for the application's needs. Tyler does wish that there was more of the user front end done so that he can work ahead and expand on connecting the front end to the back end, but doesn't blame anyone for this due to midterm week lining up with the end of the Sprint. 

## Problems Encountered
For Tyler, there was initially a problem getting MongoDB to play nice with HTML. For security reasons the Athlete Creation HTML wouldn't allow MongoDB to be implemented. HTML throws warnings/errors when a database is potentially exposed in the file. Because of this Tyler had to find a way to separate data gathering and data showing aspects of the stack. Tyler solved this problem by implementing Mongoose. Mongoose is a MongoDB tool that, when paired with Express, helps establish the connection between getting data from the front end and storing that data in the database. Tyler had to restructure the MongoDB functions created in sprint 1 to work with Mongoose, which thankfully didn't take much time. 

## Projected Progress
Tyler thinks the velocity of progress in Sprint 3 will be similar to or better than it was with Sprint 2. Now that Exams and larger deadlines are out of the way for a while, he thinks more effort will be focused on achieving goals in the project. Tyler views Sprint 3 as another larger sprint because of the amount of work that still needs to be done as a whole. Linking as much of the user interface to the Database as early as possible is a big goal Tyler wants to achieve. This way more time can be spent testing interactions and working on the gamification of the application. 

## Update of Burndown Chart


Issues Modified for Sprint 2:


Issues Created for Sprint 2:


## Teamwork Reflections
Tyler is still confident in his team and trusts that they will continue to pull their weight in regards to the objectives of the sprint. He understands that Midterm week was a busy time for everyone, and doesn't blame his team if certain objectives weren't met. Tyler noticed there was a slight miscommunication between how the front end was going to be created, and plans to encourage more time spent working as a group instead of soloing objectives to prevent hiccups from happening again. 

## Conclusion
