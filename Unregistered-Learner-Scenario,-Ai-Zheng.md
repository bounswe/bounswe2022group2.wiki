## Persona
<img align="left" src="https://images.squarespace-cdn.com/content/v1/5c88336eda50d31190b37459/1558063208542-AHPVWCWOP1XVRZ1DPYX5/game%2Bdev%2Bsamantha%2Bho%2Bw%2Bcupcake.jpg" width="280" > 

<pre>
- Ai Zheng
- 17 years old, female, lives in Hong Kong
-Personality:
    *Cheerful
    *Curious
    *Artistic
    *Extroverted
-High school student
-Interested in video game art, especially 3D modelling.
</pre>

## User Story
Ai is a highschool student who has been in awe of CGI in movies and games. Her admiration became her inspiration and she got into 3D modelling recently. While looking for sources, she heard that Jack Smith, one of CG artist worked in one of her favourite movies. Interested in Jack's lectures, Ai signs in to our application to check out Jack's lecturer profile. While signing in, she decides to keep her profile private because she wants to avoid attention and she thinks a new learners profile wont help to anyone. After signing in, she searches Jack's lectures and his profile. and sees that overall learner satisfaction from Jack's courses are particularly high! Thus, she goes on to one of Jack's lectures on 3D modelling. After seeing interaction between learners, thinking about having fellow learners to talk about ideas and encouraging each other like people do in lecture's community, she enrolls. The first section after introduction is "Preparation" where Jack talks about installation and shortcuts of Blender. Ai annotates the shortcuts so that she can easily find them in the future. At the end of first lecture, Jack has set a quiz type poll to check learner's familiarity with shortcuts. Ai completes the poll and she was successful enough to earn the lecture's first badge "First Steps".

## Goals
- Since she is not registered to the app yet, firstly she wants to create an account for herself.
- She wants to look at lecturer profiles and view overall learner satisfaction from those lecturers' courses and take lectures about topics she is interested in from lecturers she choose.
- Then, she intends to earn these lectures' achievements, earn badges after completing necessary tasks or quizzes and more importantly, learn from them.
- While learning the lectures, she wants to create notes related to the learning material. Thus, she wants to connect, annotate, tag and share these notes.
- This user cares about privacy, so she wants to be able to choose who can see her profile page, achievements, badges. Furthermore, she wants to be able to block other users if she wishes.


## Pre-Conditions
- She does not have an account for the app, so she has not logged in to the app yet.
- She tries to create her account, so that the initial screen she saw is the "Create A New Account" page.
- After creating the account, she sees the page where she chooses the interests before navigating to the home screen.
- She has experience in most of the features of the app like creating notes, taking lectures, earning badges, blocking other users.


## Scenario
1. She has already downloaded the app. Initially, she launches the app.
2. In the login page, she clicks "Create a New Account" button to create a new account.
3. She fills the required information, makes his profile private and reads and accepts the privacy policy.
4. The system sends a verification email to the given email address. 
5. She verifies her email address and logins into her account.
6. At the first login, she have to select one or more topic that she interests. System directs her to the home page.
7. At the home page, she clicks the search button and types a lecturer name.
8. She reads the learner feedbacks about the courses the lecturer profile.
9. She chooses and enrolls one of the courses which she is looking for.
10. She accesses this course under the "Enrolled Courses" page.
11. She starts to learn the topic from the course contents.
12. During the learning progress, she takes notes and annotates them. 
13. At the end of the first part of the course, she takes a quiz.
14. She earns one badge from the lecturer because she finished the first part of the course.
15. To see this badge, she clicks the "Profile" button and then clicks the "Badges" button.
16. Finally, she can see her first badge here.

## Acceptance Criteria
* 1.1.1.1 Signup
     * Guests shall enter their full name, username, email address and strong passwords to be able to signup. These are the required information that users have to provide to enter the app.
     * Guests shall check the checkbox which indicates the agreement text of the privacy policy and terms&conditions to be able to signup. It is a required action.

* 1.1.1.4 Email Verification
     * A verification code with 2 minutes expiry time will be sent to the email addresses with which users signed up with.
     * Users shall enter those received verification codes to complete the process and verify themselves.

* 1.1.3.3 Browsing
     * Users should search for each other using full names.

* 1.1.2.2.11. Recommendations
     * Comments received from the ratings of the student users who have taken the courses shall be displayed in the recommendations section of the profile page.

* 1.1.3.2.3. Taking Lectures
     * User shall see the content within sections as lecturer intended.
     * Users shall navigate between sections.
     * Users shall see which sections they completed clearly.
     * Users shall be notified type of the poll they are taking beforehand.
     * Users shall receive confirmation of their expertise on the topic upon completion of a lecture.

* 1.1.3.2.4. Taking Notes
     * Users shall create notes.
     * Notes shall link to each other.
     * Users shall annotate lecture content by matching them to notes.

* 1.1.2.1.11. Achievements
     * Achievements earned from the courses shall be displayed in the achievements section of the profile page.