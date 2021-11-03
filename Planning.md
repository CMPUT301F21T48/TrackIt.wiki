# Overall Breakdown:   
Project Planning Update 11 Nov 2021    
We have met our targets for Project  Part 2 and have over 50% coverage on intended Use Cases.   
What remains to be done for Project Part 3 are Map operations, Follow requests, grant and deny permission to follow, the photograph for a habit event to be taken with the camera within the app and manually reorder habits on my list of habits.

One lesson we've learned is the workflow of building an Android app. We have a heavy reliance on up-front work on Views and linking them up to listeners and interaction objects, and Shari and Shuyang have been invaluable as dedicated UI builders who have done incredible work. We've also learned many lessons about UI elements, and Shari has refactored almost all our current views to reduce the massive visual lags we were experiencing. While costly in time, this taught us a lot of lessons about up-front design to reduce future refactoring cost.

Another lesson we've learned is the importance of backend building. We did not have a clear idea of how to use ElasticSearch or what kind of queries we would need, and our model design did not fit well with ElasticSearch, forcing us to completely redesign our models a week before the deadline. This resulted in all of our tests from Project 3 being invalidated, another costly refactor. Now that we have a better understanding of how to work with ElasticSearch, we can build what we know will be the required queries concurrently with the UIs so that developers are not waiting for things to be done, losing valuable dev time. Ty has been our dedicated backend developer and has learned a lot about ElasticSearch to support our operations.

We have reached a very good flow with project management thanks to the board that Shari set up, and our workflow in terms of self-assign, branch, develop, pullreq, review, and merge has been highly successful. We had some issues early on with branches not being resynced to dev branch, which was causing database pollution, but this has been sorted now. Jeff keeps an eye on the overall project management, pace, and quality. Communication is flowing well over Slack. Integration tests are being performed with each pullreq to ensure continuity.

We anticipate a smoother flow for Project 5, resulting in a polished deliverable that is the culmination of our strong teamwork. While we are measuring progress in terms of Use Cases, our internal workflow looks more at the chain dependencies between UI, ElasticSearch, Controllers, linking the logic together, reviewing, testing, and bugfixing. The Project board is the most accurate and up-to-date indicator of our progress and team cohesion, and serves as a good tracking mechanism for who has done what.


10 Nov
We will be meeting on Mon, 16 Oct to complete Project 3. Whatever we are unable to complete during co-working time will be split up and assigned as deliverables for a follow-up meeting on Fri, 20 Oct for finalization, with interim communication and coordination occurring over Slack. As we have already conceptualized our app with an object-oriented approach, and clarified much of our design decisions and interactions during the work for Project 2, we believe this will be a smooth project segment.

3 Nov
All team members met with TA. We divided the tasks amongst ourselves.  
Tanyaradzwa was responsible for Login and Signup.       
Abeer was responsible for Habit Events.   
David was responsible for Habits.  
kArkash was responsible for Today's Habits Activity and User Profile. 
 Shivam was responsible for Search , Notifications and User Feed
