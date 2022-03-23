# Glossary
* **Achievement:** _A title or icon associated with a user profile or account that indicates the person's skill or rank in an online community._
* **Activity:** _Regular use and participation in the application._
* **Agreement:** _The act of agreeing or of coming to a mutual arrangement._
* **Alphabetical:** _In the order of the letters of the alphabet._
* **Annotate:** _To supply with critical or explanatory notes; comment upon in notes._
* **Anonymize:** _To block or eliminate identifying information from test results, data, authorship, etc._
* **App:** _Acronym of Application._
* **Application:** _A computer program that is designed for a particular purpose._
* **Authentication:** _The act or process of establishing identity and verifying permission to access an electronic device or computer network._
* **Avatar:** _A static image that acts as a visual representation for the user._
* **Backup:** _An overflow or accumulation due to stoppage, malfunctioning, etc._
* **Badge:** _A special or distinctive mark, token, or device worn as a sign of allegiance, membership, authority, achievement, etc._
* **Bio:** _A snapshot that represents the most important information someone should know about a person._ 
* **Certification:** _Validation of knowledge or expertise in a certain area provided by trustworthy sources._
* **Channel:** _Communication platform provided within the course in order for the learners and the lecturer to interact._
* **Chapter:** _Set of Sections._
* **Comment:** _A user response to published content on the internet, written in a designated “Comments” section, often below the published content._
* **Complete:** _To bring to an end; finish._
* **Completion:** _The state of being completed._
* **Confirmation:** _The act of making valid or binding by some formal or legal act; sanction; ratify._
* **Course:** _A prescribed number of chapters, lectures and learning material in a particular field of study._
* **Delay:** _A period of time by which something is late or postponed._
* **Editor:** _A program used for writing and revising code, data, or text._
* **Embedded:** _(of text, images, sound, or code) placed in a computer file, HTML document, software program, or electronic device._
* **Encrypt:** _To encipher or encode, To convert (a message, information, etc.) into code._
* **Ethical:** _Pertaining to or dealing with morals or the principles of morality; pertaining to right and wrong in conduct._
* **Evaluation:** _An act or instance of evaluating or appraising._
* **Expertise:** _Expert skill or knowledge; expertness; know-how._
* **Feedback:** _Evaluative information derived from such a reaction or response._
* **Filter:** _An algorithm that categorizes, sorts, prioritizes, or blocks data through rule-based protocols._
* **Follow:** _To having a contact with Users and get in touch more easily_
* **Highlight:** _To emphasize or make prominent._
* **Inactivity:** _Lack of app use or interaction for a continuous amount of time._
* **Incomplete:** _A temporary grade indicating that a student has not fulfilled one or more of the essential requirements for a course._
* **In-person:** _With the personal presence or action of the individual specified._
* **Interaction:** _Communication or direct involvement with someone or something._
* **Interface:** _A device or program enabling a user to communicate with a computer._
* **Kick out:** _Informal to eject or dismiss._
* **Knowledge base:** _A store of information or data that is available to draw on._
* **Lecture:** _A single piece of course that contains learning materials that will be used together._
* **Link:** _An object, as text or graphics, linked through hypertext to a document, another object, etc._
* **Log out:** _Go through the procedures to conclude use of a computer, database, or system._
* **Message:** _A piece of information that is sent through Channel which contains letters and emojis._
* **Milestone:** _A significant point of progress that is reached in a course._
* **Note:** _A brief comment or explanation._
* **Notification:** _a written or printed matter that gives notice._
* **Password:** _A sequence of characters required for access to a computer system._
* **Poll:** _List of questions with options to choose from and no correct answer._
* **Privacy:** _The quality or state of being apart from company or observation._
* **Private:** _A piece of information that can only be seen by chosen users._
* **Profile Page:** _A general view of the online identity with the accumulated experiences throughout the application._
* **Protocol:** _A set of conventions governing the treatment and the formatting of data in an electronic communications system._
* **Public:** _A piece of information that can be seen by all users._
* **Quiz:** _A short test containing questions with a determined correct answer._
* **Score:** _An account or reckoning originally kept by making marks on a tally._
* **Section:** _A single piece of indivisible lecture content like a pdf file, text, or video._
* **Security:** _Various ways of protecting a computer's internet account and files from intrusion by an outside party._
* **Semantic Search:** _Semantic search is an alternative to the lexical search where contextual meaning is used to improve the accuracy of the results._
* **Sender:** _Who sends a Message._
* **Sign up:** _To join an App, first step to involve in._
* **Tag:** _Something used for identification or location._
* **Typeface:** _Design of the lettering that can include variation in size, weight, slope, width etc._
* **Timestamp:** _A record that shows the time at which something happened or was done._
* **User:** _A person utilizing the application._

***

# Requirements

## 1. Functional Requirements

### 1.1. 🧍 User Requirements

<details><summary>1.1.1. 🔑 Authentication</summary><blockquote>

<details><summary>1.1.1.1. Signup</summary>

* 1.1.1.1.1. Guests shall enter their full name, username, email address and strong passwords to be able to signup. These are the required information that users have to provide to enter the app.
* 1.1.1.1.2. Guests shall check the checkbox which indicates the agreement text of the privacy policy and terms&conditions to be able to signup. It is a required action.

</details>

<details><summary>1.1.1.2. Login</summary>

* 1.1.1.2.1. Users shall provide their username and passwords to be able to login if they logged out or they are kicked out due to long inactivity.

</details>

<details><summary>1.1.1.3. Almost Done</summary>

* 1.1.1.3.1. Users may provide additional information about their birth date, state of education, location, gender just after the signup stage (just before navigating to the home screen).
* 1.1.1.3.2. Users may select some lessons, educational topics and titles which they are interested in after the signup stage.
</details>

<details><summary>1.1.1.4. Email Verification</summary>

* 1.1.1.4.1. A verification code with 2 minutes expiry time will be sent to the email addresses with which users signed up with.
* 1.1.1.4.2. Users shall enter those received verification codes to complete the process and verify themselves.
</details>

<details><summary>1.1.1.5. Forgot Password</summary>

* 1.1.1.5.1. Users shall write their email addresses to receive a verification code if they forgot their passwords
* 1.1.1.5.2. Users shall write the verification code they received on a new page
* 1.1.1.5.3. If the verification code is matched with the sent one, the users will be directed to a new page to reset the old password
* 1.1.1.5.4. They shall enter a new password and the old password is replaced with the new one.
</details>


<details><summary>1.1.1.6. Logout</summary>

* 1.1.1.6.1. Users shall be able to log out whenever they want from the settings screen.

</details>

<details><summary>1.1.1.7. Delete Account</summary>

* 1.1.1.7.1. Users shall be able to delete their accounts whenever they want from the settings screen.
* 1.1.1.7.2. All personalized information about the deleted users have to be anonymized or completely deleted according to the privacy policy that will be determined later on.

</details>

<details><summary>1.1.1.8. Change Password</summary>

* 1.1.1.8.1. Users shall be able to change their passwords in their profile screen.
* 1.1.1.8.2. When a user intents to change his/her password, a verification mail with a code will be sent to the registered email address.
* 1.1.1.8.3. Users shall enter those verification codes to verify the password change requests.
* 1.1.1.8.4. If this flow is completed successfully, users will be able to replace the old passwords with the ones they newly determined.

</details>

</blockquote></details>

<details><summary>1.1.2. 🗿 Profile Page</summary><blockquote>

<details><summary>1.1.2.1. Student Profile Page</summary><blockquote>

* 1.1.2.1.1 Student users shall have a profile page.
* 1.1.2.1.2 Student users shall be able to edit their profile page.
* 1.1.2.1.3 Full name of the student user shall be able to seen on their profile pages.
* 1.1.2.1.4 Student users shall have an avatar.
* 1.1.2.1.5 A default avatar shall be assigned to the student profile pages to be displayed.
* 1.1.2.1.6 Student users shall be able to change their avatars.
* 1.1.2.1.7 Student users shall have a bio in their profile pages.
* 1.1.2.1.8 Student users shall be able to edit their bio in their profile pages.

<details><summary>1.1.2.1.9. Interests and Knowledge</summary>

* 1.1.2.1.9.1 Student users shall identify their interest areas and display them in their profile pages.
* 1.1.2.1.9.2 Knowledge base of the student users based on the courses taken and passed successfully and the scores from those courses shall be displayed in the profile pages.
* 1.1.2.1.9.3 Knowledge base of the student shall be consisted of main fields of study the courses are about.
* 1.1.2.1.9.4 Each completed course shall be displayed under the section of its relevant field of study in the knowledge base section of their profile page.
* 1.1.2.1.9.5 Main fields of study shall be displayed in the order of descending number of courses completed for each field of study.
* 1.1.2.1.9.6 Number of courses completed successfully shall be displayed in the knowledge base section of the profile page for each main field of study.
* 1.1.2.1.9.7 Number of badges earned from each completed course shall be displayed in the knowledge base section of the profile page for each completed course.

</details>

<details><summary>1.1.2.1.10. Progress Tracking</summary>

* 1.1.2.1.10.1 Student users shall keep track of their progress in each course from their profile page.
* 1.1.2.1.10.2 Completed courses shall be displayed in the progress tracking section of the profile page.
* 1.1.2.1.10.3 Incomplete courses shall be displayed in the progress tracking section of the profile page.
* 1.1.2.1.10.4 Completion percentage for incomplete courses shall be displayed in the progress tracking section of the profile page.
* 1.1.2.1.10.5 Scores taken from the evaluation tools of the courses shall be displayed in the progress tracking section of the profile page for each completed and incomplete course.
* 1.1.2.1.10.6 Total time spent on the course shall be displayed in the progress tracking section of the profile page for both completed and incomplete courses.

</details>

<details><summary>1.1.2.1.11. Achievements</summary>

* 1.1.2.1.11.1 Achievements earned from the courses shall be displayed in the achievements section of the profile page.
* 1.1.2.1.11.2 Student users shall choose a particular number of achievements to be highlighted in the achievements	section of their profile pages.
* 1.1.2.1.11.3 Student users shall change their highlighted achievements by choosing another earned achievement.
* 1.1.2.1.11.4 Most rare achievement earned by the student users based on the earning rate of this achievement across the whole platform shall be displayed in the achievement section of the profile page of the student users.

</details>

</blockquote></details>

<details><summary>1.1.2.2. Educator Profile Page</summary><blockquote>

* 1.1.2.2.1 Educator users shall have a profile page.
* 1.1.2.2.2 Educator users shall be able to edit their profile page.
* 1.1.2.2.3 Full name of the educator user shall be able to seen on their profile pages.
* 1.1.2.2.4 Educator users shall have an avatar.
* 1.1.2.2.5 A default avatar shall be assigned to the educator profile pages to be displayed.
* 1.1.2.2.6 Educator users shall be able to change their avatars.
* 1.1.2.2.7 Educator users shall have a bio in their profile pages.
* 1.1.2.2.8 Educator users shall be able to edit their bio in their profile pages.


<details><summary>1.1.2.2.9. Interests and Knowledge</summary>

* 1.1.2.2.9.1 Educator users shall identify their interest areas and display them in their profile pages.
* 1.1.2.2.9.2 Knowledge base of the educator users based on the verified certifications towards a certain field of study shall be displayed in the profile pages.
* 1.1.2.2.9.3 Knowledge base of the educator shall be consisted of main fields of study the verified certifications are about.
* 1.1.2.2.9.4 Each verified certification shall be displayed under the section of its relevant field of study in the knowledge base section of their profile page.

</details>

<details><summary>1.1.2.2.10. Reputation</summary>

* 1.1.2.2.10.1 Educator users shall keep track of their reputation from the reputation section of their profile page.
* 1.1.2.2.10.2 Average ratings earned from the student users that has taken a particular course from the educator users shall be displayed in the reputation section of the educator profile page.
* 1.1.2.2.10.3 Average ratings part of the reputation section of the educator users’ profile pages shall be consisted from the courses they are teaching.
* 1.1.2.2.10.4 Courses in the average ratings part of the reputation section of the educator users’ profile pages shall be displayed in the order of descending average rating.
* 1.1.2.2.10.5 If two or more courses have the same average rating then they shall be displayed in the alphabetical order.
* 1.1.2.2.10.6 A basic statistical analysis for each course an educator user teaches shall be displayed in the reputation section of the educator profile page.
* 1.1.2.2.10.7 The basic statistical analysis shall be consisted of a bar chart for each course an educator user teaches.
* 1.1.2.2.10.8 The bar chart shall show the total number of student users that have rated for each rating point for each course an educator user teaches.

</details>

<details><summary>1.1.2.2.11. Recommendations</summary>

* 1.1.2.2.11.1 Comments received from the ratings of the student users who have taken the courses shall be displayed in the recommendations section of the profile page.
* 1.1.2.2.11.2 Educator users shall choose a particular number of comments to be highlighted in the recommendations	section of their profile pages.
* 1.1.2.2.11.3 Educator users shall change their highlighted comments by choosing another received comment.
* 1.1.2.2.11.4 Name and the first letter of the surname of the student users of the displayed comment shall be displayed alongside its comment text.
* 1.1.2.2.11.5 Exact date when the displayed comment is received shall be displayed alongside its comment text.
* 1.1.2.2.11.6 Rating point received shall be displayed alongside its comment text.

</details>

</blockquote></details>

</details>

</blockquote></details>

<details><summary> 1.1.3 👩🏼‍💻 User Interaction</summary><blockquote>

<details><summary>1.1.3.1. User-User Interaction</summary>

* 1.1.3.1.1. Users shall see each others profiles. 

* 1.1.3.1.2. Users shall be able to track each other.

* 1.1.3.1.3. Users shall see information regarding people they track such as tracked persons profile, achievements, and activities.

* 1.1.3.1.4. Users shall share notes with each other.

* 1.1.3.1.5. Users shall be able to organize meetings by specifying 3 fields: 

1. duration
2. place
3. date

</details>

<details><summary> 1.1.3.2. User-Lecture Interaction</summary>

<details><summary> 1.1.3.2.1. Creating Lectures</summary>

* 1.1.3.2.1.1. Lecturer shall state the lectures topic in a specified field for browsing and searching purposes.

* 1.1.3.2.1.2. Lecturers shall create “sections” under lectures.

* 1.1.3.2.1.3. Sections shall deliver lecture material in text, visuals, and embedded videos.

* 1.1.3.2.1.4. Lecturers shall be able to edit material in sections in an online, in-platform editor.

* 1.1.3.2.1.5. Lecturer should be able to group sections under “chapters”.

</details>

<details><summary>1.1.3.2.2. Editing Lectures</summary>

* 1.1.3.2.2.1. Lecturer shall be able to edit lectures by adding new sections or/and chapters.

* 1.1.3.2.2.2. Lecturer shall be able to edit existing sections.

* 1.1.3.2.2.3. Lecturer should be able to set his/her lecture as private or public.

* 1.1.3.2.2.4. Lecturer should be able to set his/her sections as private or public.

</details>

<details><summary> 1.1.3.2.3. Taking Lectures</summary>

* 1.1.3.2.3.1. User shall see the content within sections as lecturer intended.

* 1.1.3.2.3.2. Users shall navigate between sections.

* 1.1.3.2.3.3. Users shall see which sections they completed clearly.

* 1.1.3.2.3.4. Users shall be notified type of the poll they are taking beforehand.

* 1.1.3.2.3.5. Users shall receive confirmation of their expertise on the topic upon completion of a lecture. 

* 1.1.3.2.3.6. Users shall be able to rate lectures. 

* 1.1.3.2.3.7. Lectures shall include a communication channel where user can interact with other users and the lecturer. This channel is to be defined.

</details>

<details><summary> 1.1.3.2.4. Taking Notes</summary>

* 1.1.3.2.4.1. Users shall create notes.

* 1.1.3.2.4.2. Notes shall link to each other.

* 1.1.3.2.4.3. Users shall annotate lecture content by matching them to notes.

</details>
<details><summary> 1.1.3.2.5. Community Events</summary>

* 1.1.3.2.5.1. Users who are qualified as lecturers shall create community events.

* 1.1.3.2.5.2. These events shall include currently enrolled students.

* 1.1.3.2.5.3. These events are only specified to various courses.

* 1.1.3.2.5.4. These events have a specific date, duration and limit for the number of participants.

</details>

</details>

<details><summary> 1.1.3.3 Browsing</summary>

* 1.1.3.3.1 Users shall browse lectures specifically recommended to themselves.

* 1.1.3.3.2 Users shall search and sort lectures according to lecture’s: 

1. Lecturer
2. Subjects
3. Name
4. Rating

* 1.1.3.3.3 Users shall search for each other using usernames.

* 1.1.3.3.4 Users should search for each other using full names.

</details>

</blockquote></details>

<details><summary> 1.1.4 📝 Lectures</summary><blockquote>


<details><summary> 1.1.4.1 Lecture Structure</summary>

* 1.1.4.1.1. Lectures shall have a unique name.

* 1.1.4.1.2. Lectures shall contain sections either as a group of chapters or as individual sections, each having their own titles.

* 1.1.4.1.3. Sections shall contain a single text or video.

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
  * 1.2.2.5 The system shall notify learners that they should give feedback about their teachers whose course they have completed recently.
  * 1.2.2.6 The system shall notify users when other users invite them to an organized in-person meeting.
  * 1.2.2.7 The system shall notify students when lecturers create polls to help them contribute to some decisions taken during the lecture.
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
* 2.2.2. Users should be able to decide who can see their profiles.
* 2.2.3. Users should be able to block other users.
* 2.2.4. Lectures can be private or public. If a lecture is private, its content should not be visible to every user in the app.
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