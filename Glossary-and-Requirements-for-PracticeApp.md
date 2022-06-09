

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

12. **Preferences:** The learning preferences of a student consisting of the topics the student wants to learn and the level that the student wants to learn. 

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
> <summary> 1.2.2.1 Main Page </summary> 
>
>* 1.2.2.1.1 Main page shall include navigations to the the required functionalities of the user. 
>* 1.2.2.1.2 System shall be able to allow users to log-out from their main pages.
>  </details>
>  <details>
>
> <summary> 1.2.2.2 Student Pages </summary> 
>
>* 1.2.2.3.1 Student **enroll** page shall be able to allow student users to enroll a course that they specify.
>* 1.2.2.3.2 Student **Give Rate** page shall be able to allow users to give rate a course that they specify.
>* 1.2.2.3.3 Student **My Courses** page shall be able to show the courses that the student is enrolled .
>* 1.2.2.3.4 Student **Specify Preferences** page shall be able to show the student preferences and allow the student to add more.
>
>  </details>
>  <details>
>
> <summary> 1.2.2.3 Teacher Pages </summary> 
>
>* 1.2.2.4.1 Teacher **Add Course** page shall be able to allow teacher users to add a course that they specify.
>* 1.2.2.4.2 Teacher **Course Statistics** page shall be able to allow teacher users to check the statistics of a course they specify.
>* 1.2.2.4.3 Teacher **Delete Course** page shall be able to allow teacher users to delete a course that they specify.
>* 1.2.2.4.4 Teacher **My Courses** page shall be able to allow teacher users to see their courses.
>
>  </details>


</details>

<details>

<summary> 1.2.2 Recommendations </summary>

>* 1.2.3.1 Students should be able to see the recommended courses.
>* 1.2.3.2 The recommeded courses will be decided based on the preferences the students specified.


</details>







</details>


### 2. Non-functional Requirements
<details>
<summary> 2.1 Privacy </summary>
 
>* 2.1.1 The platform should comply with all rules regarding [KVKK](https://www.kvkk.gov.tr/) and [GDPR](https://gdpr.eu/).

</details>

<details>
<summary> 2.2 Security </summary>
 
>* 2.2.1 URL endpoints shouldn't be accessible to the guest user. 
>* 2.2.2 The system should encrypt passwords with [SHA-256](https://en.wikipedia.org/wiki/SHA-2) algorithm using a randomly generated salt. Passwords hashes and the respective salt shall be stored in the database.
>* 2.2.3 Users cannot be able to perform actions without priveleges not defined for them. For example users should not access to data of another user.


</details>

<details>
<summary> 2.3 Accessability </summary>

>* 2.3.1 The platform should be accessed via web interface which should be responsive and support Chrome, Safari and Mozilla.
>* 2.3.2 The platform language should be English and support [UTF-8](https://en.wikipedia.org/wiki/UTF-8) character encoding. 

</details>
<details>
<summary> 2.4 Performance & Realiability </summary>
 
>* 2.4.1 At least 150 registered users with their actions should be satisfied simultaneosly.
>* 2.4.2 At least 1500 guest users should be able to inspect the system. 
>* 2.4.3 A user should have a response in at most 3 seconds excluding the delay based on the machine that the user uses.
</details>
<details>
<summary> 2.5 Standards </summary>
 
>* 2.5.1 The project should satisy the rules of W3C Standards.  
>* 2.5.2 The semantic should be based on wikidata.org.


</details>
