# Glossary
* **Achievement:** _Earnable success token that displays the completion of a course or other general accomplishments._
* **Activity:** _User behaviour including creating on enrolling in courses, earning badges and achievements. Displayed on user profile for public users._
* **Annotate:** _To supply with critical or explanatory notes; comment upon in notes._
* **Authentication:** _The steps of establishing identity and verifying permission to access the platform._
* **Avatar:** _A static image that acts as a visual representation for the user._
* **Badge:** _Earnable success token that displays accomplishments within a course, created by the lecturer._
* **Bio:** _A short text field edited by the user that is displayed on the user profile page._ 
* **Channel:** _Communication platform provided within the course in order for the learners and the lecturer to interact._
* **Comment:** _A text of feedback provided with the rating when evaluating a course._
* **Course:** _A prescribed number of chapters, lectures and learning material in a particular field of study._
* **Evaluation:** _Rating and feedback given about lectures by users who participated as learners._
* **Event:** _In-person meetings organised by the lecturer of a course, displayed on the course page. Includes geolocation, date, duration and person capacity._
* **Filter:** _An algorithm that categorizes, sorts, prioritizes, or blocks data through rule-based protocols._
* **Follow:** _Establish contact with another user in order to get in touch more easily and view their activities._
* **Highlight:** _To emphasize or make prominent._
* **Inactivity:** _Lack of app use or interaction for a continuous amount of time._
* **Incomplete:** _A temporary grade indicating that a learner has not fulfilled one or more of the essential requirements for a course._
* **Interface:** _Graphic display of the application that makes it easier for use._
* **Knowledge base:** _A store of information or data that is available to draw on._
* **Learner:** _User enrolled in a course._
* **Lecture:** _A single part of the course that contains learning materials that will be used together._
* **Lecturer:** _The user that created the course, is responsible for uploading educative content and has admin privileges._
* **Message:** _A piece of information that is sent through Channel which contains letters and emojis._
* **Milestone:** _A significant point of progress that is reached in a course._
* **Note:** _A text of comment or explanation created by the user._
* **Poll:** _List of questions with options to choose from and no correct answer._
* **Private:** _A piece of information that can only be seen by chosen users._
* **Profile Page:** _Special page created for each user that contains their information._
* **Public:** _A piece of information that can be seen by all users._
* **Quiz:** _A short test containing questions with a determined correct answer._
* **Reputation:** _Overall representation of how well a user's courses have been rated._
* **Semantic Search:** _Semantic search is an alternative to the lexical search where contextual meaning is used to improve the accuracy of the results._
* **Tag:** _Label used to categorize or identify content._
* **Typeface:** _Design of the lettering that can include variation in size, weight, slope, width etc._._
* **User:** _A person utilizing the application._

***

# Requirements

## 1. Functional Requirements

### 1.1. 🧍 User Requirements

<details><summary>1.1.1. 🔑 Authentication</summary><blockquote>

<details><summary>1.1.1.1. Signup</summary>

* 1.1.1.1.1. Guests shall enter their username, email address and strong passwords to be able to signup. These are the required information that users have to provide to enter the app.
* 1.1.1.1.2. Guests shall check the checkbox which indicates the agreement text of the privacy policy and terms&conditions to be able to signup. It is a required action.

</details>

<details><summary>1.1.1.2. Login</summary>

* 1.1.1.2.1. Users shall provide their username and passwords to be able to login if they logged out or they are kicked out due to long inactivity.

</details>

<details><summary>1.1.1.3. Email Verification</summary>

* 1.1.1.3.1. Users shall enter the received verification codes (via their registered email addresses) to complete the email verification process.
</details>

<details><summary>1.1.1.4. Forgot Password</summary>

* 1.1.1.4.1. Users shall firstly enter the email addresses they signed up and then the verification code they received.
* 1.1.1.4.2. Users shall enter a new password if the verification code is matched so that the old password is replaced with the new one.
</details>

<details><summary>1.1.1.5. Logout</summary>

* 1.1.1.5.1. Users shall be able to log out whenever they want from the settings screen.

</details>

<details><summary>1.1.1.6. Change Password</summary>

* 1.1.1.6.1. Users shall be able to request a password change in their profile screens.
* 1.1.1.6.2. Users shall enter the verification codes they received to verify their password change requests.
* 1.1.1.6.3. Users shall be able to replace their old passwords by writing their newly determined passwords after the verification.

</details>

</blockquote></details>

<details><summary>1.1.2. 🗿 Profile Page</summary><blockquote>

* 1.1.2.1. Users shall have a profile page.
* 1.1.2.2. Users shall be able to edit their profile page.
* 1.1.2.3. Full name of the users shall be able to seen on their profile pages.
* 1.1.2.4. Users shall have an avatar.
* 1.1.2.5. Users shall be able to change their avatars.
* 1.1.2.6. Users shall have a bio in their profile pages.
* 1.1.2.7. Users shall have a "My Events" section on their profile pages.
* 1.1.2.7. Users who are qualified as "Lecturer" will see the events they have organized on their "My Events" section with the headline: "You are the organizer!".
* 1.1.2.7. Users who are qualified as "Learners" will see the events they are participating in on their "My Events" section with the headline: "You are participating!".

<details><summary>1.1.2.8. Interests and Knowledge</summary>

* 1.1.2.8.1. Users shall identify their interest areas and display them in their profile pages.
* 1.1.2.8.2. Users shall view the knowledge base, consisting the courses, they have successfully completed.
* 1.1.2.8.3. Users shall view the total number of badges they have earned for each course in their knowledge base.
* 1.1.2.8.4. Users shall view the total number of completed courses and earned badges in their knowledge base.

</details>

<details><summary>1.1.2.9. Achievements</summary>

* 1.1.2.9.1. Users shall view the achievements they earned from the courses they have studied in the achievements section of their profile pages.
* 1.1.2.9.2. Users shall be able to change the achievements, which are displayed in the achievements section of their profile pages.
* 1.1.2.9.3. Users shall be able to view the most rare achievement they have earned based on the earning rate of this achievement across the whole platform, from the achievements section.

</details>

<details><summary>1.1.2.10. Learner Profile</summary><blockquote>

<details><summary>1.1.2.10.1. Progress Tracking</summary>

* 1.1.2.10.1.1. Users shall keep track of their progress in each course from their profile page.
* 1.1.2.10.1.2. Users shall view both the completed and incomplete courses with their completeness status in the progress tracking section.

</details>

<details><summary>1.1.2.10.2. Lecture Notes</summary>

* 1.1.2.10.2.1. Users shall view their notes taken from the courses in the lecture notes section of their profile pages.
* 1.1.2.10.2.2. Users shall view the most recent time of edit for each lecture note.

</details>

<details><summary>1.1.2.10.3. Annotations</summary>

* 1.1.2.10.3.1. Users shall access the annotations they have added for course material from the annotations section of their profile pages.
* 1.1.2.10.3.2. Users shall be able to browse their annotations by category, by course, by history, and by upvotes they have received.
* 1.1.2.10.3.3. Users shall be able to see how many annotations they have and from how many categories, from how many courses and the total number of upvotes they have received.

</details>

</blockquote></details>

<details><summary>1.1.2.11. Lecturer Profile</summary><blockquote>

<details><summary>1.1.2.11.1. Courses and Reputation</summary>

* 1.1.2.11.1.1. Users shall be able to see the courses they have provided teaching material as a lecturer and their reputation in their profile pages.
* 1.1.2.11.1.2. Users shall view the cover photo, a basic bar chart that shows the rate of stars and the average rating they have received for each course in the lecturer profile section.
* 1.1.2.11.1.3. Users should be able to enroll a course, which is provided by the owner of the profile page from the lecturer profile section.

</details>

<details><summary>1.1.2.11.2. Recommendation</summary>

* 1.1.2.11.2.1. Users shall be able to see the feedback they have received for the courses they provide teaching material in the recommendations section.
* 1.1.2.11.2.2. Users shall be able to view comment and star rating for each feedback, alongside the commentator’s name and first letter of their surname, a basic profile picture with their initials, and the name of the course.

</details>

</details>

</blockquote></details>

<details><summary> 1.1.3 👩🏼‍💻 User Interaction</summary><blockquote>

<details><summary>1.1.3.1. User-User Interaction</summary>

* 1.1.3.1.1. Users shall see each others profiles. 

* 1.1.3.1.2. Users shall be able to track each other.

* 1.1.3.1.3. Users shall see information regarding people they track such as tracked persons profile, achievements, and activities.

* 1.1.3.1.4. Users shall be able to share notes with each other.

</details>

<details><summary> 1.1.3.2. User-Lecture Interaction</summary>
<blockquote>
<details><summary> 1.1.3.2.1. Creating Lectures</summary>

* 1.1.3.2.1.1. Lectures shall be given a unique title during creation.

* 1.1.3.2.1.2. Lecturer shall state the lectures topic in a specified field for sake of categorization.

</details>

<details><summary>1.1.3.2.2. Editing Lectures</summary>

* 1.1.3.2.2.1. Lecturer shall be able to edit lecture material.

* 1.1.3.2.2.2. Lecturer shall be able to delete lectures.

* 1.1.3.2.2.3. Lecturer should be able to set a part of the lecture as hidden to be able to edit in different times.

</details>

<details><summary> 1.1.3.2.3. Taking Lectures</summary>

* 1.1.3.2.3.1. Users shall see the content within sections as lecturer intended.

* 1.1.3.2.3.2. Users shall navigate in lecture material.

* 1.1.3.2.3.3. Users shall see which parts of the lecture they completed.

* 1.1.3.2.3.4. Users shall be notified type of the poll they are taking beforehand.

* 1.1.3.2.3.5. Users shall receive confirmation of their expertise on the topic upon completion of a lecture. 

* 1.1.3.2.3.6. Users shall be able to rate lectures. 

* 1.1.3.2.3.7. Users may need to complete some polls for unlocking some sections of the lecture. 

</details>

<details><summary> 1.1.3.2.4. Notes and Annotation</summary>

* 1.1.3.2.4.1. Each user shall have his/her notes section under each lecture.

* 1.1.3.2.4.2. User shall create and edit notes under notes section via typing.

* 1.1.3.2.4.3. User shall be able to  mention other notes from other lectures or/and other users in his/her.

* 1.1.3.2.4.5. Users shall annotate lecture content by matching lecture content to notes.

</details>

<details><summary> 1.1.3.2.5. Community Events</summary>

* 1.1.3.2.5.1. Users who are qualified as lecturers shall create community events.

* 1.1.3.2.5.2. These events shall include currently enrolled learners.

* 1.1.3.2.5.3. These events are only specified for various courses, which means some courses may not have an event-creating ability.

* 1.1.3.2.5.4. These events have a specific date, duration, and limit for the number of participants.

* 1.1.3.2.5.5. Lecturers can give a brief description of the topics of discussion for the event.

* 1.1.3.2.5.6. Lecturers are able to cancel events that they have created.

* 1.1.3.2.5.7. These events will be visible on the course info page along with the date, duration, and the number of participants.

* 1.1.3.2.5.8. Enrolled students will be able to notify that they will be joining community events with a button click.

* 1.1.3.2.5.9. The number of students who will join the event will be visible to both lecturers and students. 

</details>

</details>
</blockquote></details>

<details><summary> 1.1.4 📝 Lectures</summary><blockquote>


<details><summary> 1.1.4.1 Lecture Structure</summary>

* 1.1.4.1.1. Lectures shall have a unique name.

* 1.1.4.1.2. Lectures shall contain sections either as a group of chapters or as individual sections, each having their own titles.

* 1.1.4.1.3. Sections shall contain texts and hyperlinks within the texts.

* 1.1.4.1.4. Lectures shall have 2 sections named “Introduction” and “Events” that cannot be part of any chapter.

* 1.1.4.1.5. Introduction section shall provide a overview of lecture content consisting of lecturer, description,and topics.
* 1.1.4.1.6. Description in the introduction shall be a text or video.

* 1.1.4.1.7. Event section shall contain events specific to the sections lecture.

</details>

<details><summary> 1.1.4.2 Lecture Privacy</summary>

* 1.1.4.2.1. Lecturer shall be able to set lectures, chapters, and sections as private.
* 1.1.4.2.2. Lecturers shall be able to authorize learners to see private lectures, chapters, or sections.
* 1.1.4.2.3. Private lectures shall have public chapters and sections meaning that all users who can see the lecture can see these chapters and sections. 


</blockquote>
</details>

### 1.2. 💻 System Requirements

<details><summary>1.2.1. 💡 Recommendations </summary><blockquote>

* 1.2.1.1. Users will get various courses as recommendations.
* 1.2.1.2. These recommendations will be based on users' preferences about the topics of courses. Courses that have similar topics will be chosen to recommend.
* 1.2.1.3. The recommendations will be displayed on the courses' page.

</blockquote></details>
<details><summary>1.2.2. 🔔 Notifications</summary><blockquote>

<br />

  * 1.2.2.1 Users shall get notifications from the system.
  * 1.2.2.2 The system shall notify users regarding incoming messages from their communication channels.
  * 1.2.2.3 The system shall notify users when other users share notes with them.
  * 1.2.2.4 The system shall notify learners when they achieve a milestone regarding their progress with respect to a course.
  * 1.2.2.5 The system shall notify learners that they should give feedback about their lecturers whose course they have completed recently.
  * 1.2.2.6 The system shall notify users when other users invite them to an organized in-person meeting.
  * 1.2.2.7 The system shall notify learners when lecturers create polls to help them contribute to some decisions taken during the lecture.
  * 1.2.2.8 The mobile app system shall notify mobile users in such a way that they are kept engaged.
     * 1.2.2.8.1 The system shall send a notification to the users who do not open the app for at least 1 day.
  * 1.2.2.9 Users shall be able to switch their notifications on or off.
  * 1.2.2.10 The system shall notify users when other users follow them.
  * 1.2.2.11 The system should notify users about other users they follow.
     * 1.2.2.11.1 These notifications should be on the activities or accomplishments of the people they follow.

</blockquote></details>
<details><summary>1.2.3. 🔎 Searching and Browsing </summary><blockquote>

<br />

  * 1.2.3.1 The system shall implement semantic searching.
  * 1.2.3.2 The system shall allow users to search for other users.
     * 1.2.3.2.1 The system shall allow searching for users by their username.
     * 1.2.3.2.2 The system should suggest users based on full name when search query gives no result for usernames.
  * 1.2.3.3 The system shall allow users to search for courses.
  * 1.2.3.4 The system shall offer filters for search results.
     * 1.2.3.4.1 The system shall allow users to filter search results as only users, only educator users or only courses.
  * 1.2.3.5 The system shall allow users to browse for recommended courses.
  * 1.2.3.6 The system shall allow users to browse for courses offered by an educator on the educator's profile page.
  * 1.2.3.7 The system shall allow users to browse their notes.
  * 1.2.3.8 The system shall allow users to browse for notes filtered by their tags.
  * 1.2.3.9 The system shall allow users to browse the activities and achievements of users they follow on the user's profile page.
</blockquote></details>

<details><summary>1.2.4. 📝 Lectures </summary><blockquote>


* 1.2.4.1. The system shall set the user created the lecture as the lecture’s lecturer.
* 1.2.4.2. Newly created lectures, chapters, and sections shall set as private initially as long as the lecturer states otherwise.


</blockquote>
</details>

<details><summary>1.2.5. 💬 Chat </summary><blockquote>

* 1.2.5.1. The chat features should be unique to the lecture. There is no common channel for the entire community.
* 1.2.5.2. Learners can be in contact with lecturers through chat. 
* 1.2.5.3. The chat should include the feature of creating events.
* 1.2.5.4. The chat should include a timestamp for each message and the senders' name should be at top of the each message.
* 1.2.5.5. The sender's name should direct the user to his/her profile page.
* 1.2.5.6. The chat messages should be stored.

</blockquote>
</details>

<details><summary>1.2.6. 🏁 Almost Done </summary><blockquote>

* 1.2.6.1. System shall allow users to optionally provide additional information about their full names, birth date, state of education, location, gender just after the signup stage.
* 1.2.6.2. System should allow users to select some lessons, educational topics, and titles which they are interested in in the almost done stage.

</blockquote>
</details>

<details><summary>1.2.7. 🗑️ Delete Account </summary><blockquote>

* 1.2.7.1. System shall allow users to delete their accounts whenever they want from the settings screen.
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


* 2.1.1. System should have both a Web interface and an Android application. These two interfaces must provide same features but different interactions.
     * 2.1.1.1. Mobile App should be designed to keep mobile users engaged.
* 2.1.2. System should support [UTF-8](https://developer.mozilla.org/en-US/docs/Glossary/UTF-8) character encoding.
* 2.1.3. System should support English and Turkish languages.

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
* 2.5.2 The system should place more important things like headers or logos in the top left corner. The logo serves as a landmark that orients users when they first land on a page and helps them identify the website they are visiting.
* 2.5.3 The system should provide a direct feedback mechanism. The moment people interact with the system, we should offer an indication of the success or failure of their actions. 
* 2.5.4 The system should have a well-chosen typeface that should be readable and clean without diverting too much attention from the rest of the design.
</details>

<details><summary>2.6. 🌋 Disaster Recovery </summary><blockquote>

 
* 2.6.1 The system should get backups and send them off-site at regular intervals for the possibility of disasters.
* 2.6.2 When the disaster occurs, the backup protocol should be activated; the last taken backup will be uploaded and the site will be updated in a short time.
</details>