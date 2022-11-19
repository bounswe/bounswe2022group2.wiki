# Meeting \#4

## Details
 
📅 **Date:**
16.11.2022

📍 **Location:** 
 Discord

🕐 **Duration:** 19.15 - 20.50

📝 **Note Taker:** Muhammed Enes Sürmeli

👥  **Attendees:**   
- [x] Altay Acar
- [x] Gökay Yıldız
- [x] Koray Tekin
- [x] Muhammed Enes Sürmeli

## Agenda
1. Creating mock data using JSON file format
2. Determining Learning Space implementation details
3. User specific Learning Space list
4. User specific elements
5. Learning Space creation page
6. Material creation page
7. Changing URL without refreshing page
8. Leave button for a user who signed up for the Learning Space page
9. Discussion Forum section design for Learning Space
10. Notes section design for Learning Space
11. Scroll to top button
12. Annotation implementation
13. Annotation trials using mock data or text
14. Learning Space Components


## Discussion
1. We decided to create mock data using JSON file format. In this way, we will be able to create fake endpoints for ourselves and run tests as we want on our frontend pages and components without waiting for the creation of backend endpoints.
2. We have clarified the implementation details of the Learning Space Page by determining how the various design parts in the page will be, together with the topics such as which button will be where and which button will have what function regarding the learning space. For example, for a user registered in a learning space, the text "Already Joined" should appear instead of the "Join" on the respective button.
3. The task of returning the Learning Space lists of registered users to the frontend will be discussed with the backend team at our weekly group meeting on next Tuesday and the implementation details will be clarified. For example, we can return all lists at the Login endpoint.
4. We also talked about the details of how some components that should be user-specific can be implemented in the application, and we decided that they should be handled in the same way as the previous point.
5. We talked about the details of the page about creating a Learning Space and decided that the person concerned should continue to work on the issue opened last week.
6. Since the material adding page will mostly look like the Learning Space creation page, we decided that it would be more appropriate to do it after the Learning Space creation page is finalized.
7. It will be examined how to go to a different URL by clicking on a part of the page without refreshing the page, and will be thoroughly investigated by all frontend team members while implementing their designs.
8. We decided to take action by asking our T.A., Alper, at our customer meeting next Tuesday, whether there will be a leave button next to the already joined button for a user who has registered on the Learning Space page.
9. We decided to design and implement the Discussion Forum and Notes sections on the Learning Space page next week, after the current tasks are completed.
10. We decided that it would be more appropriate to talk in the later stages of the frontend development about whether to put a scroll to top button for pages with a relatively large number of posts, in order not to slow down the pace of current implementations.
11. For the implementation of Annotation, we searched for different resources on the internet and decided that all team members should examine the possible solutions individually.
12. By adding mock data or texts to the frontend part, we decided to make various trials on the integrated version of the annotation solutions we researched.
13. We discussed the specifics of the Learning Space Page's components and determined that the individual in question should keep working on the issue that was opened last week.
14. We decided that the responsible person should close the change password page issue after making the necessary changes on the related pull request and finalize all the code work.


## Action Items 

| # | Details | Assignee(s) | Due | Issue |
|:-:|:--------|:-----------:|:---:|-- |
| 1 | Frontend: Learning Space page creation of initial layout | Koray Tekin | 23.11.2022 - 23.59 |[#541](https://github.com/bounswe/bounswe2022group2/issues/541)|
| 2 | Frontend: Research on Annotation Implementation | Koray Tekin | 23.11.2022 - 23.59 |[#526](https://github.com/bounswe/bounswe2022group2/issues/526)|
| 3 | Documenting the Meeting Notes for the Frontend Meeting 4 | Muhammed Enes Sürmeli | 19.11.2022 - 23.59 |[#548](https://github.com/bounswe/bounswe2022group2/issues/548)|
| 4 | Frontend: Create Learning Space Page | Mehmet Gökay Yıldız | 23.11.2022 - 23.59 |[#543](https://github.com/bounswe/bounswe2022group2/issues/543)|
| 5 | Frontend: Implementation of Categories Page | Altay Acar | 23.11.2022 - 23.59 |[#544](https://github.com/bounswe/bounswe2022group2/issues/544)|
| 6 | Frontend: Implementation of Components on Learning Space Page | Muhammed Enes Sürmeli | 23.11.2022 - 23.59 |[#549](https://github.com/bounswe/bounswe2022group2/issues/549)|
| 7 | Frontend: Change Password Screen | Mehmet Gökay Yıldız | 23.11.2022 - 23.59 |[#530](https://github.com/bounswe/bounswe2022group2/issues/530)|