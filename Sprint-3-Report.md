Sprint 3 Report
Prepared By: Tyler Hay, Dillon Viilo, AJ Natzic

## Intended Progress
The GV Athletic Training team's third sprint was focused on continuing the progress made in Sprint 2. For the front end, the ultimate goal was to make as much progress as possible building React pages for both the Super User and the student user interfaces so that different user inputs could be tested and verified in the backend. In the backend, the goal was to fully integrate the MERN (MongoDB, Express, React, Node) stack so the team members on the front end could start testing the new React windows. 

## Progress Reflection
Tyler's primary goal was working on the back end to make sure the MERN stack would be functional. In the back end, he created API endpoints for the database server, created CRUD operations to edit and move data in and out of the database, and started learning React to make HTTP POST/GET requests. The HTTP requests ping the API endpoints which in turn call the CRUD operations. One visual example of Tyler's progress is within our "Manage Students" tab in the Super User interface where he got a table to dynamically fill with the list of students in the database. 

Dillon spent his time creating more content for the super user side of the application. He focused on creating tables that would be easy for Tyler to import data into by simply importing an object close to a JSON. These tables are easily to sort and look through different data. To make sure this was testable, Dillon filled the database with test data. After Tyler connected the data to the page, the test data can be displayed and sorted on the tables. Dillon also spent time determining how image mapping will be used and working with Tyler about how data will be processed.

AJ's primary goal was creating the athlete screens on the front-end in React, and making sure that all of these screens formatted nicely on mobile. AJ completed the design of all of the athlete screens, and they look very similar to the PowerPoint designs created by Dillon, with some minor changes to make it look better on a phone screen. All the screens include a `<form>`, with `<input>` tags. AJ hopes this will make Tyler's job easier of hooking up his database work to the back-end. AJ believes that taking time to learn bootstrap paid off, as now the screens look good on both mobile and web.


## Problems Encountered
For Tyler, figuring out how to fully unify the MERN stack was challenging. Diving into the topic with very little knowledge of React or Routes and HTTP Requests made it very confusing at first. Tyler read a guide and watched videos on the MERN stack to better understand how everything connected and eventually figured out how to get input from the React frontend to the backend, and ultimately to the database. Now that he has at least one working example in our project, Tyler is confident he can apply the same methods for the rest of the front end. 

The biggest problem that Dillon has encountered is determining how athlete customization will work. Acquiring and retrieving the data is the easy part but finding a React component that can help display a customized character is a little bit harder to determine. Once this is determined, using the athlete will be easier due to image mapping and interaction. Building a character may require building custom assets to fit our sponsors requirements but also might be outside the scope of the project.

The biggest issues AJ encountered was getting the screens to look good on mobile and getting React to play nice with Bootstrap. Once AJ found out how to adjust the main screen `<div>` size to the size of the viewport (the size of the phone screen), this made development of the rest of the screens much easier. Another issue was that many of the bootstrap examples in the documentation used syntax that would cause React to not compile correctly. Which meant that AJ had to rewrite a lot of these examples to work in React. 

## Projected Progress
Tyler is unsure of the projected progress for Sprint 4 at the moment. His goal is to continue to hooking in the front end to the rest of the stack and expanding on the CRUD operations as they are needed. His progress for this is ultimately reliant on his team mates working on the front end. Now that Tyler has a full understanding and experience with the MERN stack, he is willing and able to help out his team mates on their tasks if needed. 

Because the project is so front loaded, Dillon things the team is technically behind in progress. However, there is still a good amount of time to catch up. In terms of projected progress, it is evident now that the team’s original approximation was optimistic. The teams overall lack of experience with React and time researching how to utilize all of its features has been causing substantial loss of progress. 

AJ has created and designed the front-end to look as close to Dillon's Powerpoint as possible. However, the navigation buttons do not do anything yet in the back-end. AJ may need help from Dillon for connecting the navigational buttons to the back-end so that the user screens can be clicked through. In addition, AJ is hoping to add some icons to the front-end for these navigational buttons (for example, the back button should be an arrow, not just labeled "back"). AJ will also work with Tyler and help him connect his back-end database to his user front-end.

## Update of Burndown Chart
![Burndown Chart](https://github.com/ajnatzic/WhatsWrongLouie/blob/master/Sprint3_BDReport.PNG)

The first tick down in the burndown chart represents when we reorganized the file directory for the repository. This was a big step in getting the super-user side of the application to run on everyone's local environment. The last tick down in the burndown chart is when the Athlete screens were finalized and pushed to the master branch. For next sprint, we are going to create more issues so that the burndown chart looks better for when we present to the class. 

Issues Modified for Sprint 4:

#43 and #44: Implementing treatment functionality has been extended


Issues Created for Sprint 4:

#48: Finish POST/GET request functions for the front end. This way all of the app windows will have some form of input/output functionality.

#49 Allow SuperUser to create scenarios

#50 Organize information in Tables

#51 Enable Image Mapping

#52 Create Customizable Characters

#53 Re-implement Google Sign-In on user-side front-end. Make the sign-ins work with the MongoDB database

#54 Add navigation button functionality. 

#55 Add example References and settings screen.


## Teamwork Reflections
Tyler has been keeping up with informing his team on his progress, and often asks the team what their plans for progress are. However, he has noticed that communication between the team could be better. Keeping everyone updated with progress and schedules would allow the team to plan ahead and work together towards completing necessary tasks. Tyler plans to continue encouraging communication and offering help.  

Dillon believes that it is within the team’s best interest to start working together at this point in the project. The team needs to move past the research phase and start creating product. Dillon does feel like that inability to meet due to the current pandemic has made it harder to communicate. Certain situations would be easier to resolve in person. He still has faith that the team is working their hardest and putting in their best effort to get as much production does as possible.

AJ believes that communication between the team is essential for this next sprint. Now that the front-end screens look good on mobile and web, it is important that we focus on connecting the front-end to the back-end for the user side of the application. It is clear that everyone on the team is on the same page for priorities, and we all want to get the basic functionality of the user side of the application working for this next sprint.

## Conclusion

The team in the next sprint will focus on production. While research is still required, it is important for the sponsors to see results and know that their application is being worked on. While most operations are done on the back end, the sponsors still needs something tangible they can see to feel comfortable with the progress being made.