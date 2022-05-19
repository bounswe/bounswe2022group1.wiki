

# Glossary for Practice Online Learning Platform
1. **Online Learning Platform:** An online platform that enables student to learn by their own without face-to-face communication. 

2. **Teacher:** Anyone who knows a topic well and willing to teach it to other people. 

3. **Learner:** Anyone who is interested in learning.

4. **e-learning:** Learning from digital platforms instead of on-site education. 

5. **User Profile:** A virtual entity for the real user, which includes collection of information about a user describing her interests and knowledge. 

6. **Recommendations:** Suggestions that are offered to the user considering their personal traits, previous usage, likes etc. 

7. **Learning Environment:**  An environment containing all the learning related things or activities. This includes teacher, learner, learning platform, quizzes, assignments and learning place...   

8. **Reputation:** A score for teachers gathered by the feedbacks of learners that evaluates the teaching performance.

9. **Learning Experience:** All the things related to learner's individual learning process. That includes their progress, feedbacks, evaluations etc. 

10. **Course Statistics:** The statistics related to a course: i.e. its rating, number of attendees etc. 

11. **RESTful API:** An architectural style for distributed hypermedia [systems](https://restfulapi.net).

# Requirements 
### 1. Functional Requirements
### 1.1 User Requirements
<details>

  <summary> 1.1.1 Authentication </summary>

> <details>
> <summary> 1.1.1.1 Sign up </summary>
>
>* 1.1.1.1.1 Users shall sign up to enroll the courses on the online learning platform by specifying their username and password in the sign-up process.
>* 1.1.1.1.2 Guest user’s username should not be taken by another account beforehand.
>* 1.1.1.1.3 When guest user signs up, she is redirected to sign-in page.
></details>
> <details>
>
> <summary> 1.1.1.2 Username, password </summary>
> 
>* 1.1.1.2.1 A user shall select a unique username and a password containing at least 8 letters. 
></details>
> <details>
>
>
> <summary> 1.1.1.3  Sign in </summary>
> 
>*  1.1.1.4.1 A user shall enter her password correctly to log in.   
></details>

</details>

<details>

 <summary> 1.1.2 Profile </summary>
 
><details>
>
><summary> 1.1.2.1 Profile Specifications </summary>
>
>* 1.1.2.1.1 Every user shall have a profile page or customized main index page. 
>* 1.1.2.1.2 A student user shall be able to specify their interests-preferences.  
>* 1.1.2.1.5 A user shall be able to see her courses (attended or offered). 
></details>
>
>
>
></details>
<details>

 <summary> 1.1.3 Guest </summary>

>* 1.1.3.1 Guest users shall be able to sign-up
>* 1.1.3.2 Guest users shall be able to sign-in

></details>

<details>

 <summary> 1.1.4 Student </summary>

>* 1.1.4.1 A user who is registered as a student during the sign up process is considered as a student.
>* 1.1.4.2 Student shall be able to enroll a course.
>* 1.1.4.3 Student shall be able to give rate to courses. 
>* 1.1.4.4 Students shall be able to see their courses.
>* 1.1.4.5 Student shall be able to specify their preferences by providing topic and the degree of level they want to learn.
></details>

<details>

 <summary> 1.1.5 Lecturer </summary>

>* 1.1.5.1 A user who is signed up as a teacher shall be considered as a lecturer.
>* 1.1.5.2 Lecturer shall be able to add a course.
>* 1.1.5.3 Lecturer shall be able to see their course statistics.
>* 1.1.5.4 Lecturer shall be able to delete a course.
>* 1.1.5.5 Lecturer shall be able to see their courses. 

></details>





### 1.2 System Requirements

<details>

 <summary> 1.2.1 Pages </summary>

>  <details>
>
> <summary> 1.2.2.1 Profile Page </summary> 
>
>* 1.2.2.1.1 Profile page shall include profile picture, username and personal information considering user's privacy settings. 
>* 1.2.2.1.2 System shall be able to allow users to edit their profile picture and personal information on their profile page.
>* 1.2.2.1.3 There shall be a follow button on every user's profile page, which users use to follow other people.
>
>  </details>
>  <details>
>
> <summary> 1.2.2.2 Main Page </summary> 
>
>* 1.2.2.2.1 Main page shall include timeline for logged in users and most popular courses for the guest users. 
>
>  </details>
>  <details>
>
> <summary> 1.2.2.3 My Courses Page </summary> 
>
>* 1.2.2.3.1 My courses page shall show the courses that a user is enrolled or that a user created.  
>
>  </details>
>  <details>
>
> <summary> 1.2.2.4 Course Pages </summary> 
>
>* 1.2.2.4.1 A course page shall include the course overview if a user is not enrolled yet, or the course content fully if a user is enrolled. 
>* 1.2.2.4.2 A course page shall be able to be fully customizable by a teacher. 
>* 1.2.2.4.3 A course page shall include a note-taking part. 
>
>  </details>


</details>

<details>

<summary> 1.2.3 Recommendations </summary>

>* 1.2.3.1 Users will see recomended courses in the homepage.
>* 1.2.3.2 The recommeded courses will be decided based on their interests that they chose at the beginning, courses to which users enrolled, and what they searched.


</details>

<details>

 <summary> 1.2.4 Note Taking </summary>

>
>* 1.2.4.1 Users should have a page to take notes while taking the course.
>* 1.2.4.2 Users should have access to different colors and fonts while taking notes.
>* 1.2.4.3 User notes should stay unchanged when user loggs off.
>

</details>

<details>

 <summary> 1.2.5 Annotations </summary>

>
>* 1.2.5.1 System shall support creating annotation on the screen.
>* 1.2.5.2 System shall support to add text or images to the annotation.
>* 1.2.5.3 System shall create hyperlink in the annotation if given text is a link.
>


</details>

<details>

 <summary> 1.2.6 Communication Channels </summary>

>  <details>
>
> <summary> 1.2.6.1 Messaging </summary> 
>
>* 1.2.6.1.1. System should support direct messaging between the registered users.
>* 1.2.6.1.2  System should mark up all messages with corresponding timestamp just right corner of the username.
>* 1.2.6.1.3  System should put the username of the sender just above the message.
>* 1.2.6.1.4  System should hide messages happening between two users from the others.
>* 1.2.6.1.5  System should save the messages in the database for forever.
>* 1.2.6.1.6  System should support sharing of resource like image.
>* 1.2.6.1.7  System should support text messages for discussing ideas.
>* 1.2.6.1.8  System should support asking and answering questions.
>* 1.2.6.1.9  System should support sharing of notes with other users.
>
>  </details>
>  <details>
>
> <summary> 1.2.6.2 Forum </summary> 
>
>* 1.2.6.2.1 System must have communication channels support.
>* 1.2.6.2.2 System should support leaving comment for the lecturer.
>* 1.2.6.2.3 System should support leaving comment for the course.
>* 1.2.6.2.4 System should support sharing of resource like image.
>* 1.2.6.2.5 System should make everyone to be able to write into forum page for discussing ideas.
>* 1.2.6.2.6 System should support asking and answering questions on the forum.
>* 1.2.6.2.7 System should make lecturers be able to create pools in three modes: anonymous mode, multiple answers, and quiz mode.
>
>  </details>
</details>


### 2. Non-functional Requirements
<details>
<summary> 2.1 Privacy </summary>
 
>* 2.1.1 The platform must comply with all rules regarding [KVKK](https://www.kvkk.gov.tr/) and [GDPR](https://gdpr.eu/).
>* 2.1.2 User should register only accepting the privacy policy based on KVKK and GDPR.

</details>

<details>
<summary> 2.2 Security </summary>
 
>* 2.2.1 Registering email address should be valid and unique because of using that email address to activate account, change password.
>* 2.2.2 Passwords must be at least 8 characters long and includes at least one uppercase letter, one lowercase letter, one number, one special character.
>* 2.2.3 The system shall encrypt passwords with [SHA-256](https://en.wikipedia.org/wiki/SHA-2) algorithm using a randomly generated salt. Passwords hashes and the respective salt shall be stored in the database.
>* 2.2.4 Users cannot be able to perform actions without priveleges not defined for them. For example users should not access to data of other users.
>* 2.2.5 New access tokens should be generated for every user and api endpoints should be protected with access tokens.
>* 2.2.6 All inputs should be validated in order to mitigate attacks like [SQL injection](https://en.wikipedia.org/wiki/SQL_injection).

</details>

<details>
<summary> 2.3 Accessability </summary>

>* 2.3.1 The platform should be accessed via Android application and web interface which should be responsive and support Chrome, Firefox, Safari, Edge and Opera. 
>* 2.3.2 The platform language should be English and support [UTF-8](https://en.wikipedia.org/wiki/UTF-8) character encoding. 

</details>
<details>
<summary> 2.4 Performance & Realiability </summary>
 
>* 2.4.1 At least 1.000 registered users with their actions should be satisfied simultaneosly.
>* 2.4.2 At least 15.000 guest users should be able to inspect the system. 
>* 2.4.3 A user should have a response in at most 1.5 seconds excluding the delay based on the machine that the user uses.
>* 2.4.4 The system should back up every data related the project in every 1 hour.
>* 2.4.5 Updates on the system are done at the time that usage of the system has least users. This time will be determined 2 months after the first start.
</details>
<details>
<summary> 2.5 Standards </summary>
 
>* 2.5.1 The project should satisy the rules of W3C Standards.  
>* 2.5.2 The semantic should be based on wikidata.org.


</details>
