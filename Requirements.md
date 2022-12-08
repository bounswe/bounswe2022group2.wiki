# Glossary
* **Achievement:** _Earnable success token that displays the completion of a course or other general accomplishments._
* **Activity:** _User behavior including creating on enrolling in learning spaces. Displayed on user profile for the other users._
* **Administrator:** _User with additional privileges in a course, the course admin is the course creator by default. Additional admins can be determined by the course creator optionally._
* **Annotate:** _To supply with critical or explanatory notes; comment upon in notes._
* **Authentication:** _The steps of establishing identity and verifying permission to access the platform._
* **Avatar:** _A static image that acts as a visual representation for the user._
* **Bio:** _A short text field edited by the user that is displayed on the user profile page._ 
* **Comment:** _A text of feedback provided with the rating when responding to an entry in the learning space._
* **Learning-Space:** _A co-learning platform instance where users can share various materials, on a specified subject._
* **Event:** _In-person meetings organized by the lecturer of a course, displayed on the course page. Includes geolocation, date, duration and person capacity._
* **Filter:** _An algorithm that categorizes, sorts, prioritizes, or blocks data through rule-based protocols._
* **Follow:** _Establish contact with another user in order to get in touch more easily and view their activities._
* **Forum:** _Communication platform provided within the course in order for the learners and the lecturer to interact._
* **Highlight:** _To emphasize or make prominent._
* **Inactivity:** _Lack of app use or interaction for a continuous amount of time._
* **Incomplete:** _A temporary grade indicating that a learner has not fulfilled one or more of the essential requirements for a course._
* **Interface:** _Graphic display of the application that makes it easier for use._
* **Knowledge base:** _A store of information or data that is available to draw on._
* **Co-learner:** _User enrolled in a learning space._
* **Message:** _A piece of information that is sent through Forum which contains letters and emojis._
* **Milestone:** _A significant point of progress that is reached in a course._
* **Note:** _A text of comment or explanation created by the user._
* **Poll:** _List of questions with options to choose from and no correct answer._
* **Private:** _A piece of information that can only be seen by chosen users._
* **Profile Page:** _Special page created for each user that contains their information._
* **Public:** _A piece of information that can be seen by all users._
* **Quiz:** _A special type of poll containing questions with a determined correct answer._
* **Reputation:** _Overall representation of how well a user's learning spaces have been rated._
* **Semantic Search:** _Semantic search is an alternative to the lexical search where contextual meaning is used to improve the accuracy of the results._
* **Strong password:** _A password whose length is at least 8 and which contains at least one number, one upper and one lower case letter._
* **Tag:** _Label used to categorize or identify content._
* **Typeface:** _Design of the lettering that can include variation in size, weight, slope, width, etc._
* **User:** _A person utilizing the application._

***

# Requirements

## 1. Functional Requirements

### 1.1. 🧍 User Requirements

<details><summary>1.1.1. 🔑 Authentication</summary><blockquote>

<details><summary>1.1.1.1. Signup</summary>

* 1.1.1.1.1. Guests shall enter an unused username, an unregistered email address, and a strong password to signup.
* 1.1.1.1.2. Guests shall agree to the privacy policy and terms&conditions to signup.

</details>

<details><summary>1.1.1.2. Login</summary>

* 1.1.1.2.1. Users shall provide their usernames and passwords to log in.

</details>

<details><summary>1.1.1.3. Email Verification</summary>

* 1.1.1.3.1. Users shall enter the received verification codes (via their registered email addresses) to complete the email verification process.
</details>

<details><summary>1.1.1.4. Forgot Password</summary>

* 1.1.1.4.1. Users shall first enter the email addresses they signed up with and then the verification code they received.
* 1.1.1.4.2. Users shall be authenticated after verification and be logged in.
</details>

<details><summary>1.1.1.5. Logout</summary>

* 1.1.1.5.1. Users shall be able to log out.

</details>

<details><summary>1.1.1.6. Change Password</summary>

* 1.1.1.6.1. Users shall be able to change their passwords from the settings screen.

</details>

</blockquote></details>

<details><summary>1.1.2. 🗿 Profile Page</summary><blockquote>

* 1.1.2.1. Users shall have a profile page.
* 1.1.2.2. Users shall be able to edit their profile page.
* 1.1.2.3. Users shall be abke to display their full name on their profile pages.
* 1.1.2.4. Users shall have an avatar.
* 1.1.2.5. Users shall be able to change their avatars.
* 1.1.2.6. Users shall have a bio in their profile pages.
* 1.1.2.7. Users shall have a "My Events" section on their profile pages.
* 1.1.2.8. Users shall be able to determine their profile page visibility as public or private.
* 1.1.2.9. Followers, Follows, My Events, Interest Areas, Achievements, Progress, Notes, and Annotations sections shall be hidden on private profiles.

<details><summary>1.1.2.10. Interests and Knowledge</summary>

* 1.1.2.10.1 Users shall identify their interest areas
* 1.1.2.10.2 Users shall display their interest areas in their profile pages

</details>

<details><summary>1.1.2.11. Achievements</summary>

* 1.1.2.11.1. Users shall be able to earn achievements via the completion of a specific amount of Learning Spaces with related topics.
* 1.1.2.11.2. Users shall view their achievements from the achievements section of their profile pages.

</details>


<details><summary>1.1.2.12. Progress Tracking</summary>

* 1.1.2.12.1. Users shall be able to track their progress.

</details>

<details><summary>1.1.2.13. Notes</summary>

* 1.1.2.13.1. Users shall view their notes taken on a learning space in the notes section of their profile pages.

</details>

<details><summary>1.1.2.14. Annotations</summary>

* 1.1.2.14.1. Users shall be able to annotate post images and texts in learning spaces.
* 1.1.2.14.2. Users shall be able to view annotations made by other users.
* 1.1.2.14.3. Users shall be able to browse annotations by category, by course, by history, and by upvotes they have received.
* 1.1.2.14.4. Users shall access the annotations they have added for course material from the annotations section of their profile pages.
</details>


<details><summary>1.1.2.15. Learning Spaces and Reputation</summary>

* 1.1.2.15.1. Users shall be able to see all learning spaces they created or enrolled in.

</details>

<details><summary>1.1.2.16. Recommendation</summary>

* 1.1.2.16.1. Users shall be able to see the feedback they have received for their learning content contributions in the recommendations section.

</details>

</blockquote></details>

<details><summary>1.1.3 👩🏼‍💻 User Interaction</summary><blockquote>

<details><summary>1.1.3.1. User-User Interaction</summary>

* 1.1.3.1.1. Users shall see each other's profiles. 
* 1.1.3.1.2. Users shall be able to follow each other.
* 1.1.3.1.3. Users shall see the information of people they follow; their achievements and activities.
* 1.1.3.1.4. Users shall be able to share notes with each other.
* 1.1.3.1.5. Users shall be able to block other users.
* 1.1.3.1.6. Users could prevent other users to see their profile by blocking them.


</details>


<details><summary>1.1.3.2. User-Learning Space Interaction</summary>

<blockquote>

<details><summary>1.1.3.2.1. Creating Learning Space & Content</summary>

* 1.1.3.2.1.1. Users shall enter a title and description and choose an icon and categories to create a lecture.
* 1.1.3.2.1.2 Participants shall be able to add polls and notes as learning material.
* 1.1.3.2.1.3 Participants shall organize learning material in chapters.

</details>

<details><summary>1.1.3.2.2. Editing Learning Spaces</summary>

* 1.1.3.2.2.1. Users shall be able to edit all material they provided.
* 1.1.3.2.2.2. Users shall be able to delete learning spaces they created.

</details>

<details><summary>1.1.3.2.3. Enrolling to Learning Spaces </summary>

* 1.1.3.2.3.1. Users shall see the content within sections.
* 1.1.3.2.3.2. Users shall be able to navigate learning material in the order they desire.
* 1.1.3.2.3.3. Users shall know the type of poll they are participating in beforehand.
* 1.1.3.2.3.4. Users shall receive confirmation of their expertise on the topic upon completion of a lecture. 
* 1.1.3.2.3.5. Users shall be able to review other users in terms of providing learning material by giving stars and optionally providing feedback.
* 1.1.3.2.3.6. Users shall be able to report inappropriate comments in the discussion forum of the lecture.

</details>

<details><summary>1.1.3.2.4. Notes and Annotation</summary>

* 1.1.3.2.4.1. Each user shall have his/her notes section under each lecture.
* 1.1.3.2.4.2. Users shall create and edit notes under the notes section via typing.
* 1.1.3.2.4.3. Users shall be able to mention other notes from other learning spaces or/and other users in his/her.
* 1.1.3.2.4.4. Users shall connect, annotate and tag notes.

</details>

<details><summary>1.1.3.2.5. Community Events</summary>

* 1.1.3.2.5.1. Participants shall be able to create community events for that learning space.
* 1.1.3.2.5.2. Created events shall only be available to currently enrolled learners.
* 1.1.3.2.5.3. Created events should have a specific date, duration, location and limit for the number of participants.
* 1.1.3.2.5.4. The event creator can give a brief description of the topics of discussion for the event.
* 1.1.3.2.5.5. Event creators shall be able to cancel events that they have created.
* 1.1.3.2.5.6. Created events should be visible on the learning space info page along with the date, duration, location and number of participants.
* 1.1.3.2.5.7. The number of learners who will join the event will be visible on the event information. 

</details>

<details><summary>1.1.3.2.6. Creating Polls</summary>

* 1.1.3.2.6.1 Users shall be able to create anonymous polls, multiple answer polls, and quiz polls as part of learning space material.

</details>

<details><summary>1.1.3.2.7. Discussions Forum</summary>

* 1.1.3.2.7.1. Participants of a learning space shall be able to create discussion posts.
* 1.1.3.2.7.2. The discussion's theme should be detectable during the creation of a discussion also chapter-specific and lecture-specific options for context should be available.

</details>

</details>

</blockquote></details>

<details><summary>1.1.4 📝 Learning Space Structure</summary><blockquote>

* 1.1.4.1. Participants shall deliver learning material in form of posts which contain text and images.
* 1.1.4.4. Learning Space shall have the main page where users can see introduction, events, sections, notes, annotations, and polls.
* 1.1.4.5. The creator of a learning space shall be able to add additional admins to the learning space.
* 1.1.4.6. Every learning space shall have a general discussion forum.
* 1.1.4.7. Every learning space shall have a discussion forum per chapter.


</details>

<details><summary>1.1.5 🛂 Administration</summary><blockquote>

* 1.1.5.1. Admin shall evaluate reports and takes action accordingly.
* 1.1.5.2. Admin shall be able to ban users permanently and temporarily.
* 1.1.5.3. Admin shall be able to view all contents.
* 1.1.5.4. Admin shall be able to remove any content.

</details>

</blockquote>
</details>


### 1.2. 💻 System Requirements

<details><summary>1.2.1. 💡 Recommendations </summary><blockquote>

* 1.2.1.1. Users will get various learning spaces as recommendations.
* 1.2.1.2. These recommendations will be based on users' preferences about the topics of learning space. Learning spaces that have similar topics will be chosen to recommend.
* 1.2.1.3. The recommendations will be displayed on the home page.

</blockquote></details>

<details><summary>1.2.2. 🔔 Notifications</summary><blockquote>

  * 1.2.2.1 Users shall get notifications from the system.
  * 1.2.2.2 The system shall notify users who did not complete almost done section of the registration.
  * 1.2.2.3 The system shall notify users regarding any posts on the discussion forum of the lectures they take or give.
  * 1.2.2.4 The system shall notify users when other users share notes with them.
  * 1.2.2.5 The system shall notify users when they earn an achievement.
  * 1.2.2.6 The system shall notify users to give feedback after each completed lecture.
  * 1.2.2.7 The system shall notify lecturers when a user provides feedback on one of their courses.
  * 1.2.2.8 The system shall notify users when an event is created for a lecture they are taking or giving.
  * 1.2.2.9 The system shall notify users when a poll is created in a lecture they are taking.
  * 1.2.2.10 The system shall notify users when they do not use the application for more than one day.
  * 1.2.2.11 Users shall be able to turn their notifications on or off.
  * 1.2.2.12 The system shall notify users when other users follow them.

</blockquote></details>

<details><summary>1.2.3. 🔎 Searching and Browsing </summary><blockquote>

  * 1.2.3.1 The system shall implement semantic searching.
  * 1.2.3.2 The system shall allow users to search for other users.
     * 1.2.3.2.1 The system shall allow searching for users by their username.
     * 1.2.3.2.2 The system should suggest users based on full name when search query gives no result for usernames.
  * 1.2.3.3 The system shall allow users to search for courses.
  * 1.2.3.4 The system shall offer filters for search results.
     * 1.2.3.4.1 The system shall allow users to filter search results as only users or only courses.
  * 1.2.3.5 The system shall allow users to browse for recommended courses.
  * 1.2.3.6 The system shall allow users to browse for courses offered by a lecturer on the lecturer user's profile page.
  * 1.2.3.7 The system shall allow users to browse their notes.
  * 1.2.3.8 The system shall allow users to browse for notes filtered by their tags.
  * 1.2.3.9 The system shall allow users to browse the activities and achievements of users they follow on the user's profile page.
</blockquote></details>

<details><summary>1.2.4. 📝 Learning Spaces </summary><blockquote>


* 1.2.4.1. The system shall set the user created the lecture as the lecture’s lecturer.
* 1.2.4.2. Newly created lectures, chapters, and sections shall set as private initially as long as the lecturer states otherwise.


</blockquote>
</details>

<details><summary>1.2.5. 💬 Forum/Discussion </summary><blockquote>

* 1.2.5.1. The forum features should be unique to the lecture or to a specific chapter of any lecture. There is no common discussion channel for the entire community without topic specification.
* 1.2.5.2. Learners can be in contact with lecturers through discussions either by asking questions or giving feedback. 
* 1.2.5.3. The discussion contents should be stored.
* 1.2.5.4. The forum should include a timestamp for each entry and the sender's name should be at top of the each entry.
* 1.2.5.5. The discussion entry creator's name should direct any user to his/her profile page.

</blockquote>
</details>

<details><summary>1.2.6. 🏁 Almost Done </summary><blockquote>

* 1.2.6.1. System shall allow users to optionally provide additional information about their full names, birth date, state of education, gender just after the signup stage.
* 1.2.6.2. System should allow users to select educational topics, and titles which they are interested in in the almost done stage.

</blockquote>
</details>

<details><summary>1.2.7. 🗑️ Delete Account </summary><blockquote>

* 1.2.7.1. System shall allow users to delete their accounts.
* 1.2.7.2. All personalized information about the deleted users have to be anonymized or completely deleted according to the privacy policy that will be determined later on.

</blockquote>
</details>

<details><summary>1.2.8. 🗒️ Annotations </summary><blockquote>

* 1.2.8.1. Users shall be able to create annotations.
* 1.2.8.2. Annotations should comply to the [W3 Web Annotation Data Model](https://github.com/bounswe/bounswe2022group2/wiki/W3-Web-Annotation-Data-Model).
* 1.2.8.3. Owner of the annotations shall be able to set annotations as public or private.
* 1.2.8.4. Created annotations shall be reachable from both profile page and relevant target resource(s).
* 1.2.8.5. Annotations may have a body attribute.
* 1.2.8.6. Annotations shall have a target attribute.
* 1.2.8.7. Annotations may have more than one body attribute and may have more than one target attribute.
* 1.2.8.8. Annotations with public visibility should be listed on that annotation's creator's profile page.

</blockquote>

</details>

## 2. Non-Functional Requirements

<details><summary>2.1. 🔓 Availability and Accessibility</summary><blockquote>


* 2.1.1. System should have a Website interface that provides an web specific user experience.
* 2.1.2. System should have a Android application interface that provides an mobile specific user experience.
* 2.1.3. System should support [UTF-8](https://developer.mozilla.org/en-US/docs/Glossary/UTF-8) character encoding.
* 2.1.4. System should support English language.

</details>

<details><summary>2.2. 🔏 Privacy</summary><blockquote>

 
* 2.2.1. Ethical concerns must be considered, so system must follow the rules defined by [GDPR](https://tr.wikipedia.org/wiki/Genel_Veri_Koruma_Y%C3%B6netmeli%C4%9Fi)/[KVKK](https://tr.wikipedia.org/wiki/Ki%C5%9Fisel_Verileri_Koruma_Kurumu).
     * 2.2.1.1 A well-defined explanation about how users data will be used must be given to users.
     * 2.2.1.2 Users must agree to the Privacy Policy and User Agreement.
     * 2.2.1.3 If any change happens in the policy, users must be notified about it. 
* 2.2.2. Lectures can be private or public. If a lecture is private, its content should not be visible to every user in the app.
</details>

<details><summary>2.3.  🛡️ Security</summary><blockquote>

 
* 2.3.1 All sensitive data shall be encrypted before storing.
* 2.3.2 HTTPS protocol is required in order to access web application.
* 2.3.3 The system shall block the account if any security issue is observed. 
</details>

<details><summary>2.4.  🔧 Performance and Reliability</summary><blockquote>

 
* 2.4.1 The system should be able to handle at least 10.000 users and 500 user actions simultaneously. 
* 2.4.2 The system should have a response time of at most 2.0 seconds excluding network based delay.
</details>

<details><summary>2.5. 🧩 Usability </summary><blockquote>

 
* 2.5.1 The system should provide a user-friendly interface. It should contain a basic site map and should not contain a confusing linking system.
* 2.5.2 The system should provide a direct feedback mechanism. Upon interaction, user shall be informed about success or failure of their action. 
* 2.5.3 The system should have a well-chosen typeface that should be readable and clean.
</details>

<details><summary>2.6. 🌋 Disaster Recovery </summary><blockquote>

 
* 2.6.1 The system should get backups and send them off-site at regular intervals for the possibility of disasters.
* 2.6.2 System shall be able to reinitialize itself and continue functioning in case of an unexpected shutdown.
* 2.6.3 System shall keep logs regarding the unexpected shutdown. 
</details>