<details>
<summary>Osman Fehmi ALBAYRAK</summary>

**Member:** Osman Fehmi Albayrak, Group1, Android, Online Learning Project (OLP), [Personal Page](https://github.com/bounswe/bounswe2022group1/wiki/Osman-Fehmi-Albayrak)

**Responsibilities:** 
<br>
<details>
<summary>
Milestone1:
</summary>

* I was responsible for reviewing and updating the Class Diagram of our application. 
* I am in the android sub-group, therefore, I was responsible for implementation of the android app with my team. 
* I prepared a project plan for the android team, kept track of it and updated through the development process. 
* I was responsible for reviewing others issues and helping them.
</details>

<details>
<summary>
Milestone2:
</summary>

* I was responsible for implementing a sidebar
* I was responsible for implementing a page for changing password
* I was responsible for implementing a list displaying learning spaces 
* I was responsible for implementing the creating learning space functionality
* I was responsible for reviewing other teammates works, issues, pull requests and helping them.
</details>

<details>
<summary>
Final Milestone:
</summary>

* I was responsible for preparing a new UI/UX design for the app
* I was responsible for redesigning our application according to the new UI design
* I was responsible for improving our UI/UX design
* I was responsible for determining the Final Milestone objectives
* I was responsible for testing the android application
* I was responsible for fixing if bugs occur
* I was responsible for implementing annotations. 
* I was responsible for preparing the home page
* I was responsible for implementing a profile editing page
* I was responsible for implementing image file upload API connections
* I was responsible for creating mock data for the presentation
* I was responsible for attending PSs and meetings. 
* I was responsible for reviewing my teammates' works, helping their problems.
* I was responsible for reviewing my teammates' issues and their pull requests.
</details>

**Main Contributions:** 
<br>
<details>
<summary>
Milestone1:
</summary>

* I have created a Kotlin Project and pushed to our android branch. We followed that structure and updated it as needed.
* I have implemented a swipe view for the team, so this component can be used in other pages.
* Also implemented a Landing Page which gives general idea about fundamental features of our app.
* I have reviewed and updated the UML Class Diagram of the app. Prepared a project plan for android team.
</details>

<details>
<summary>
Milestone2:
</summary>

* I have created a sidebar for displaying main categories of learning spaces
* Determined main categories for learning spaces: Art, Science, Math, Technology and Engineering 
* I implemented a page displays learning spaces according to the selected category from the sidebar
* I added learning space create functionality to this page
* Omer and I provided a structure about API requests authorization and parameters for following at the rest of the project*
* I made the API connection of previosly designed Change Password page
* I prepared a page for resetting forgotten passwords and connected it to the Sign In page
* I prepared a search page for learning spaces and directed users from the home page
* I generated the APK of our application.
</details>

<details>
<summary>
Final Milestone:
</summary>

* We chose our app's color palette with Mustafa
* We designed the new UI/UX with Omer
* Determined what are the objectives for the Final Milestone
* Implemented a page for profile editing:
    * I redesigned this page according to the new UI
    * I added an icon for empty photo
    * I implemented upload image functionality:
        * Upon clicking upload image button an image picker shows up
        * User selects image from their device
        * Image is pulled to the applicaiton
    * I made this icon selected image if there is one
    * I added "x" button for deleting the selected image
    * Converted the uploaded image into Base64 String format
    * Requested endpoint update; changing image field type to a string
    * After the update I connected the endpoint to our API call
    * Returned user to the profile page
* Updated learning space list page according to the new UI and new endpoints:
    * Introduced the new card view to the learning spaces list
    * Binded the card view to the list
    * I specified learning space names, descriptions, created ats and owner fields on these cards
    * Requested updating fields of the related endpoints from the backend team
    * After the endpoint update I displayed information on related areas
    * Since description field added to the learning space:
        * I updated learning space create dialog by adding a description input field
        * Updated the Learning Space create API call according to the new endpoint
* Updated the sidebar according to the new UI and added couple of more functionalities to it:
    * Budemi app logo was added to the top of it
    * A line added for dividing logo and buttons
    * Going to profile functionality moved here from the home page
    * Signing out functionality moved here from the home page
    * Sidebar's width is decreased since it was overlaping nearly the whole screen
    * Made sidebar accessible from all pages
* Prepared the home page: 
    * Searchview moved to the homepage: 
        * Its color updated according to the new color palette
        * Upon clicking to the view user is directed to the search page
    * A view for favorite learning spaces added:
        * Cards designed for learning space list is used here
        * Added an empty card for displaying if there are no fav. learning spaces
        * Clicking functionality added: user is directed to the related learning space
    * A view for fav. learning space's resources added:
        * When user swipes favorite learning space on the list above resources are updated according to it
        * Clicking to a resource sends user to the resource page
        * Added empty resource view if there are no resources
* Implemented the note editing functionality
    * Made backend connections
    * When user clicked to save button, the page is refreshed and new note is pulled from the backend
* I created ~10 realistic posts for the presentation and software package
</details>

#### a. Code Related Significant Issues:
<details>
<summary>
Milestone1:
</summary>

* Implementing an initial Landing Page: [Issue #339](https://github.com/bounswe/bounswe2022group1/issues/339)
* Implementing a swipe view for Landing Page and others: [Issue #391](https://github.com/bounswe/bounswe2022group1/issues/391)
* Integrating the swipe view into the Landing Page: [Issue #393](https://github.com/bounswe/bounswe2022group1/issues/393)
</details>

<details>
<summary>
Milestone2:
</summary>

* Initial implementation of the side bar: [Issue #517](https://github.com/bounswe/bounswe2022group1/issues/517)
* Initial implementation of the list of Learning Spaces: [Issue #518](https://github.com/bounswe/bounswe2022group1/issues/518)
* Preparing API call structure: [Issue #590](https://github.com/bounswe/bounswe2022group1/issues/590)
* Implementing Change Password page: [Issue #591](https://github.com/bounswe/bounswe2022group1/issues/591)
* Final state of the Sidebar and Learning Spaces page: [Issue #607](https://github.com/bounswe/bounswe2022group1/issues/607)
* Implementing create learning space functionality: [Issue #608](https://github.com/bounswe/bounswe2022group1/issues/608)
* Implementing the reset password page: [Issue #609](https://github.com/bounswe/bounswe2022group1/issues/609)
* Implementing the search functionality for learning spaces: [Issue #628](https://github.com/bounswe/bounswe2022group1/issues/628)
* APK generation: [Issue #629](https://github.com/bounswe/bounswe2022group1/issues/629)
</details>

<details>
<summary>
Final Milestone:
</summary>

* Improved android UI: Background, button, and text style changes: [Issue #702](https://github.com/bounswe/bounswe2022group1/issues/702)
* Implemented a page for profile editing: [Issue #709](https://github.com/bounswe/bounswe2022group1/issues/709)
* Learning Space List page updated: [Issue #731](https://github.com/bounswe/bounswe2022group1/issues/731)
* Android navigation bar updated: [Issue #734](https://github.com/bounswe/bounswe2022group1/issues/734)
* Search bar moved to the home page: [Issue #767](https://github.com/bounswe/bounswe2022group1/issues/767)
* Favorite learning spaces added to the home page: [Issue #772](https://github.com/bounswe/bounswe2022group1/issues/772)
* Search View related Bug is fixed: [Issue #773](https://github.com/bounswe/bounswe2022group1/issues/773)
* Favorite learning Spaces API connection is completed: [Issue #778](https://github.com/bounswe/bounswe2022group1/issues/778)
* Resources of Fav. Learning Spaces are listed on the home page: [Issue #793](https://github.com/bounswe/bounswe2022group1/issues/793)
* Making the navigation bar accessible from all pages: [Issue #795](https://github.com/bounswe/bounswe2022group1/issues/795)
* Home Page Resource Owner Bug Fixed: [Issue #799](https://github.com/bounswe/bounswe2022group1/issues/799)
* Resource Update Bug fixed: [Issue #805](https://github.com/bounswe/bounswe2022group1/issues/805)
* Resource Notes GET Bug fixed: [Issue #806](https://github.com/bounswe/bounswe2022group1/issues/806)
* Editing Note Functionality implemented: [Issue #807](https://github.com/bounswe/bounswe2022group1/issues/807)
* Empty notes related Bug fixed: [Issue #811](https://github.com/bounswe/bounswe2022group1/issues/811)
* Profile page is implemented: [Issue #841](https://github.com/bounswe/bounswe2022group1/issues/841)
* Home page empty favorite learning spaces design: [Issue #847](https://github.com/bounswe/bounswe2022group1/issues/847)
* Learning space menu is favorite bug fix: [Issue #865](https://github.com/bounswe/bounswe2022group1/issues/865)
* Trying to implement W3C Annotations, but failed: [Issue #876](https://github.com/bounswe/bounswe2022group1/issues/876)
</details>

#### a. Management Related Significant Issues:
<details>
<summary>
Milestone1:
</summary>

* Reviewing the Class Diagram: [Issue #290](https://github.com/bounswe/bounswe2022group1/issues/290)
* Initializing and Structuring Project File: [Issue #341](https://github.com/bounswe/bounswe2022group1/issues/341)
* Preparing the Project Plan for the Android Team: [Issue #441](https://github.com/bounswe/bounswe2022group1/issues/441)
* Deliverable folder created and merged to the Master: [Issue #448](https://github.com/bounswe/bounswe2022group1/issues/448)
* Updating Scenario & Mockups for Android: [Issue #443](https://github.com/bounswe/bounswe2022group1/issues/443)
</details>

<details>
<summary>
Milestone2:
</summary>

* Customer meeting evaluation: [Issue #503](https://github.com/bounswe/bounswe2022group1/issues/503)
* Deciding the template of our application: [Issue #504](https://github.com/bounswe/bounswe2022group1/issues/504)
* Sharing what works should be done by each team member: [Issue #516](https://github.com/bounswe/bounswe2022group1/issues/516)
* Catching each others work and downloading docker: [Issue #544](https://github.com/bounswe/bounswe2022group1/issues/544)
* Meeting with back-end: [Issue #625](https://github.com/bounswe/bounswe2022group1/issues/625)
* Android UI/UX for Milestone2: [Issue #643](https://github.com/bounswe/bounswe2022group1/issues/625)
</details>

<details>
<summary>
Final Milestone:
</summary>

* Preparing UI/UX design Android for Milestone2 with Omer: [Issue #643](https://github.com/bounswe/bounswe2022group1/issues/643)
* Determining the objectives for the Milestone3: [Issue #689](https://github.com/bounswe/bounswe2022group1/issues/689)
* Necessary API updates for the profile page determined and requested from teammates: [Issue #711](https://github.com/bounswe/bounswe2022group1/issues/711)
* Necessary API updates for learning spaces determined and requested from teammates: [Issue #712](https://github.com/bounswe/bounswe2022group1/issues/712)
* Creating mock data for the Milestone 3: [Issue #924](https://github.com/bounswe/bounswe2022group1/issues/924)
* Preparing Android UI/UX and Related Codes for The Final Milestone: [Issue #956](https://github.com/bounswe/bounswe2022group1/issues/956) 
</details>

**Pull Requests:**
<details>
<summary>
Milestone1:
</summary>

* Prepared deliverables file: [PR #447](https://github.com/bounswe/bounswe2022group1/pull/447)
* Initial setup and the Landing Page: [PR #337](https://github.com/bounswe/bounswe2022group1/pull/337)
* Helped initial design of sign in and sign up pages: [PR #353](https://github.com/bounswe/bounswe2022group1/pull/353)
</details>

<details>
<summary>
Milestone2:
</summary>

* API call structure and change password API connection: [PR #568](https://github.com/bounswe/bounswe2022group1/pull/568)
* Learning space categorization and direction, bug fix for change password: [PR #593](https://github.com/bounswe/bounswe2022group1/pull/593)
* Learning space list passes members list parameter for learning space page: [PR #597](https://github.com/bounswe/bounswe2022group1/pull/597)
* Forgot password page implemented: [PR #606](https://github.com/bounswe/bounswe2022group1/pull/606)
* Learning space search functionality implemented: [PR #627](https://github.com/bounswe/bounswe2022group1/pull/627)
* Reviewing Omer's add content page PR: [PR #592](https://github.com/bounswe/bounswe2022group1/pull/592) 
* Reviewing Omer's add discussion implementation: [PR #610](https://github.com/bounswe/bounswe2022group1/pull/610) 
* Reviewing Omer's Milestone2 directories: [PR #610](https://github.com/bounswe/bounswe2022group1/pull/610)
</details>

<details>
<summary>
Final Milestone:
</summary>

* Android: UI improvements: [PR #703](https://github.com/bounswe/bounswe2022group1/pull/703)
* Profile edit page implemented: [PR #710](https://github.com/bounswe/bounswe2022group1/pull/710)
* Learning Space List UI updated: [PR #732](https://github.com/bounswe/bounswe2022group1/pull/732)
* Android: Navigation Bar Improvements: [PR #733](https://github.com/bounswe/bounswe2022group1/pull/733)
* Search bar moved to the home page: [PR #768](https://github.com/bounswe/bounswe2022group1/pull/768)
* Favorite learning spaces are listed on home page: [PR #771](https://github.com/bounswe/bounswe2022group1/pull/771) 
* Learning Space list connections done: [PR #775](https://github.com/bounswe/bounswe2022group1/pull/775) 
* Resources of Fav. Learning Spaces on the Home Page: [PR #794](https://github.com/bounswe/bounswe2022group1/pull/794)
* Android Home Page: Resource owner bug fixed: [PR #800](https://github.com/bounswe/bounswe2022group1/pull/800)
* Resource Update Bug fixed: [PR #804](https://github.com/bounswe/bounswe2022group1/pull/804)
* Notes bug fixed, update functionality implemented: [PR #808](https://github.com/bounswe/bounswe2022group1/pull/808)
* Empty notes related bug fix: [PR #811](https://github.com/bounswe/bounswe2022group1/pull/811)
* Profile page implementation is done: [PR #842](https://github.com/bounswe/bounswe2022group1/pull/842)
* Home Page Favorite Learning Spaces: [PR #848](https://github.com/bounswe/bounswe2022group1/pull/848)
* Check is favorite: [PR #864](https://github.com/bounswe/bounswe2022group1/pull/864)
* Deliverable folder created and updated for android: [PR #916](https://github.com/bounswe/bounswe2022group1/pull/916)
* APK added for deliverables: [PR #942](https://github.com/bounswe/bounswe2022group1/pull/942)
</details>

**Unit Tests:** I haven't implemented any unit tests. Since UI/UX depends on human interaction and endpoints are already tested by backend team, we did manual testing for possible cases.

**Additional Information:** 
<br>
<details>
<summary>
Milestone1:
</summary>

We had meetings constantly with the android team and helped each other a lot during the development.
</details>

<details>
<summary>
Milestone2:
</summary>

We had many meetings during the development process and helped each others a lot. We splitted works should be done until the milestone 2 during these meetings, but some pages were not implemented. As a team we tried to complete those pages, for me, I implemented forgot, change password page and search page for learning spaces additionally. Further, we could have been more prepared for the milestone2. We will try harder for the next milestone.
</details>

<details>
<summary>
Final Milestone:
</summary>

It was my and other android team members' first time dealing with Kotlin. We had tough times through the development process of this project. As a good side, I am now at a nice level of developing android applications by using Kotlin though I don't prefer it. However, we failed to implement annotations functionality no matter how hard we try. This mainly because of we are not familiar with Kotlin and its tools. Another possible factor is that we started as 4 people on android team, but at the end of the day we were 2 people. Maybe, we could have managed the process better and devoted more time to implement annotations. On the other hand, we have improved our UI and UX a lot since the Milestone 2. These improvements were so satisfying for us. Besides these technical difficulties, developing a software product with other team members gave me lots of ideas about my future career. I learnt a lot about working with a team, its difficulties and advantages. To sum up, it was tough and enlightening process, and I am as thankful as I am exhausted.  
</details>
<br>
</details>

<details>
<summary>Mustafa ATAY</summary>

**Member:**
Mustafa Atay, Group1, Backend (milestone 1 and 2), Frontend (milestone 3), Online Learning Project (OLP) - Budemi, [Personal Page](https://github.com/bounswe/bounswe2022group1/wiki/Mustafa-Atay)

**Responsibilities:**

<details>
<summary>Milestone 1</summary>

I was responsible for creating the initial Django project. I took responsibility for dockerization. I organized the file structure so that all teams could work together. Also, I was responsible for updating the fundamental features page. I added some selected Udemy courses to the group's Udemy account. Moreover, I prepared the project plan for backend team and API documentation.

</details>

<details>
<summary>Milestone 2</summary>

- I was responsible for adding environment variables to the backend project.
- I was responsible for creating models and serializers for the learning space.
- I was responsible for implementing content and learning space APIs.
- I was responsible for implementing content list endpoints.
- I was responsible for implementing enroll endpoint.
- I was responsible for implementing "edit content API".
- I was responsible for solving an issue about not being able to log out.
- I was responsible for working on a bug preventing running backend tests.
- I was responsible for implementing image upload and retrieve functionality.
- I was responsible for updating API documentation according to the endpoints I wrote and updated.
- I was responsible for writing unit tests for the endpoints that I implemented.
- I was responsible for reviewing the issue and pull requests of my friends.
- I was responsible for explaining how to use docker to run backend code to the Android team.
</details>

<details>
<summary>Milestone 3</summary>

- I was responsible for creating a new theme with colors and fonts and a new logo.
- I was responsible for implementing theme change in frontend.
- I was responsible for updating UI of profile pages and sidebar.
- I was responsible for updating footer.
- I was responsible for updating favicon of website.
- I was responsible for researching annotations on frontend.
- I was responsible for implementing text and image annotations on frontend.
- I was responsible for connecting text and image annotatitons to our backend.
- I was responsible for updating UI of landing page and detail page.
- I was responsible for debugging "newly added learning space not shown" error.
- I was responsible for updating UI of resource page.
- I was responsible for updating UI of add and edit resource pages.
- I was responsible for fixing "bugy profile page update functionality".
- I was responsible for updating UX and UI of profile page.
- I was responsible for creating mock data for the final presentation.
</details>

**Main Contributions:**

<details>
<summary>Milestone 1</summary>

I have made further contributions while initializing the project. I dockerized the backend project. I took a role while selecting the tech stack we will use as a team. Moreover, I updated the fundamental features page, added Udemy courses to our group account, and prepared project plan and API documentation.

</details>

<details>
<summary>Milestone 2</summary>

I was responsible for implementing the initial models, serializers, update method, and image uploading for the project. I took the lead in researching and learning about these areas in Django, which helped make the work of my teammates easier. In addition, I actively participated in weekly meetings and played a key role in determining the frontend UX and backend design for the project.

</details>

<details>
<summary>Milestone 3</summary>

After failure of web during the milestone 2 presentation, I switched from the backend team to the frontend team because I had more experience with React than other members of the backend team. I wanted to contribute to the team by creating a new UI and bringing the Android and frontend teams together under one theme. In addition to updating the UI, I also worked to improve the organization of the team and followed up with each member's progress, including Hüseyin Seyid Kaplan, to meet deadlines. On the technical side, I implemented fully functional text and image annotations that followed W3 standards, and also helped the backend team implement the annotations API. I believe my efforts in the frontend team had a significant impact in milestone 3 and also had a positive influence on backend and android teams.

</details>

#### a. Code Related Significant Issues:

<details>
<summary>Milestone 1</summary>

- Dockerization and Deployment into AWS EC2: https://github.com/bounswe/bounswe2022group1/issues/345
- Initialization of project: https://github.com/bounswe/bounswe2022group1/issues/354
- Organizing file structure: https://github.com/bounswe/bounswe2022group1/issues/352
</details>

<details>
<summary>Milestone 2</summary>

- [Backend - models for learning space](https://github.com/bounswe/bounswe2022group1/issues/507)
- [Backend - fix "module not found: knox" error](https://github.com/bounswe/bounswe2022group1/issues/506)
- [Backend - edit content api](https://github.com/bounswe/bounswe2022group1/issues/533)
- [Backend: Logout Endpoint](https://github.com/bounswe/bounswe2022group1/issues/531)
- [Backend - [BUG] Can Not Run Unittests](https://github.com/bounswe/bounswe2022group1/issues/539)
- [Backend - Implementing Image Upload](https://github.com/bounswe/bounswe2022group1/issues/546)
</details>

<details>
<summary>Milestone 3</summary>

- [Frontend - Creating New UI Theme](https://github.com/bounswe/bounswe2022group1/issues/720)
- [Frontend - Updating UI of Profile Pages and Side Bar](https://github.com/bounswe/bounswe2022group1/issues/753)
- [Frontend - Updating Footer](https://github.com/bounswe/bounswe2022group1/issues/754)
- [Frontend - updating favicon](https://github.com/bounswe/bounswe2022group1/issues/784)
- [Frontend - Annotation Research](https://github.com/bounswe/bounswe2022group1/issues/785)
- [Frontend - Updating UI of Landing Page, and Detail Page](https://github.com/bounswe/bounswe2022group1/issues/874)
- [Frontend - Newly Added Learning Space Not Show Error](https://github.com/bounswe/bounswe2022group1/issues/875)
- [Frontend - Updating UI of Resource Page](https://github.com/bounswe/bounswe2022group1/issues/878)
- [Frontend - Updating UI of Add and Edit Resource Pages](https://github.com/bounswe/bounswe2022group1/issues/879)
- [Frontend - Profile Page Update Functionality Not Working](https://github.com/bounswe/bounswe2022group1/issues/880)
- [Frontend - Updating UX/UI of Profile Page](https://github.com/bounswe/bounswe2022group1/issues/882)
</details>

#### a. Management Related Significant Issues:

<details>
<summary>Milestone 1</summary>

- Checking and updating fundamental features page: https://github.com/bounswe/bounswe2022group1/issues/304
- Adding courses to Udemy account: https://github.com/bounswe/bounswe2022group1/issues/328
- Preparing project plan: https://github.com/bounswe/bounswe2022group1/issues/459
- Preparing API documentation: https://github.com/bounswe/bounswe2022group1/issues/403
</details>

<details>
<summary>Milestone 2</summary>

- [[BUG] issue template doesn't work](https://github.com/bounswe/bounswe2022group1/issues/508)
- [Backend - updating API Doc](https://github.com/bounswe/bounswe2022group1/issues/595)
</details>

<details>
<summary>Milestone 3</summary>

- [Changing Theme and Logo](https://github.com/bounswe/bounswe2022group1/issues/719)
- [Backend - updating API Doc](https://github.com/bounswe/bounswe2022group1/issues/595)
- [Mustafa Atay - Creating Mock Data](https://github.com/bounswe/bounswe2022group1/issues/883)
- [Mustafa Atay - Milestone 3 Reports](https://github.com/bounswe/bounswe2022group1/issues/958)
</details>

**Pull Requests:**

<details>
<summary>Milestone 1</summary>

- Organize The Folder Structure : https://github.com/bounswe/bounswe2022group1/pull/350
</details>

<details>
<summary>Milestone 2</summary>

- [Backend First Models, Serializers and Implementation of Environment Variables](https://github.com/bounswe/bounswe2022group1/pull/513)
- [Backend Content Update Api](https://github.com/bounswe/bounswe2022group1/pull/538)
- [Backend image storing](https://github.com/bounswe/bounswe2022group1/pull/571)
- [Backend tests](https://github.com/bounswe/bounswe2022group1/pull/633)
</details>

<details>
<summary>Milestone 3</summary>

- [Frontend UI update](https://github.com/bounswe/bounswe2022group1/pull/766)
- [Frontend Annotations](https://github.com/bounswe/bounswe2022group1/pull/846)
- [update ui of landing page, detail page and fix containers](https://github.com/bounswe/bounswe2022group1/pull/873)
</details>

**Unit Tests:**

Codes are here: [#633](https://github.com/bounswe/bounswe2022group1/pull/633)

- I prepared unit tests for learning space
- I prepared unit tests for content
- I prepared unit tests for content list
- I prepared unit tests for content enroll

**Additional Information:**

<details>
<summary>Milestone 1</summary>

I had been working on this project and fulfilling my responsibilities as expected since the beginning of the class. I took further responsibility while creating initial Django project and application. However, I had a family-related urgency last week of the Milestone 1 deadline (27.10.2022 - 30.10.2022) and had to return to my family house. Unfortunately, I couldn't contribute a lot during that period.

</details>

</details>



<details>
<summary>Harun ERKURT</summary>

**Member:** Harun ERKURT, Group1, Android, Online Learning Project (OLP), [Personal Page](https://github.com/bounswe/bounswe2022group1/wiki/Harun-Erkurt)

**Responsibilities:** 

<details>
<summary> Milestone1: </summary>

* Creating first android project and branch.
* Research about udemy course for android studio and kotlin.
* Development of Sign-in page
* Researching and sharing related libraries with the team in order to ensure backend communication
* Preaparation of android mockup scenario for milestone 1.
* Review other team member's work.
* Determining code development standards
* Preparation of milestone1

</details>
<details>
<summary> Milestone2: </summary>

Preparing a homepage, preparing a splash screen, making the relevant settings on android studio. Developing a new architecture because the existing architecture has shortcomings.

</details>
<details>
<summary> Final Milestone: </summary>

* I was responsible for creating splash-screen
* I was responsible for searching 3rd party libraries to make the application interface look more modern
* I was responsible for the design and creation of landing Page
* I was responsible for redesign sign-in page
* I was responsible for redesign sign-up page
* I was responsible for integration of lottie files for animation.
* I was responsible setting android manifest and gradle configurations, and app settings.
* I was responsible for determining the Final Milestone objectives
* I was responsible for testing the android application
* I was responsible for fixing if bugs occur
* I was responsible for creating mock data for the presentation
* I was responsible for attending PSs and meetings. 
* I was responsible for reviewing my teammates' works, helping their problems.
* I was responsible for reviewing my teammates' issues and their pull requests.

</details>
**Main Contributions:** 

<details>
<summary> Milestone1: </summary>

* I created first android project and branch.
* I organized our kotlin project folder.
* I searched udemy course for android studio and kotlin and shared this information with android team
* I have implemented sign-in page for Android.
* I determined that the retrofit library should be used in order to send requests to the backend.
* I participated in writing the android mockup scenario for milestone 1.
* I participated into the all group meetings both Android and overall team.
* I reviewed my team member's work.
* I solved my team member's problems that they encounter in Android Studio.
* I made an introduction to all group 1 about how to use github to have less conflict
* I helped prepare the android related chapters for the milestone 1 report.

</details>
<details>
<summary> Milestone2: </summary>

I developed a new architecture to strengthen the communication of the application with the backend, to reduce the errors that can be received and to develop better code. I also uploaded these codes to the android_main branch. I prepared the design for the home page and prepared the splash screen. Since I haven't been able to combine the codes of my other friends yet, we didn't show it during the presentation, but we will show it in the milestone 3 presentation.

</details>
<details>
<summary> Final Milestone: </summary>

* We chose our app's color palette with Mustafa
* I designed the new UI/UX for splash screen, landing page, signin page and signup page
* Determined what are the objectives for the Final Milestone
* Implemented a page for splash screen:
    * I designed this page
    * I integrated the 3rd party libraries
    * I adjusted the waiting time on the splash screen according to the opening speed of the application
    * I added a progress bar
    * I researched lottie files in order to look more beautiful in terms of design
    * I added some lottie files
* Searching for 3rd party libraries to make the application interface look more modern:
    * Integration of 'com.airbnb.android:lottie:3.7.0' for lottie animation
    * Integration of 'com.wang.avi:library:2.1.3 for progress bar
    * Integration of "com.tbuonomo:dotsindicator:4.3" for material view pager
    * Integration of me.relex:circleindicator:2.1.6 for indicator
    * Integration of androidx.recyclerview:recyclerview:1.2.1 for displaying large sets of data in ui
* Design and Creation of Landing Page:
    * I designed the landing page
    * I added a lotie files for landing page
    * I developed related codes for landing page
* I redesigned sign-in page
* I redesigned sign-up page
* Development of Onboarding Activity: 
    * I designed the page
    * I developed related codes
    * I added three lotie files for animation
    * I added a button to go to the homepage
* Set application settings
    * I added an app icon
    * I changed application id to com.budemi.app
    * I fixed gradle build error
    * I fixed linking reseorce error
    * I generated a keystore for building signed apk
* Research on Lottie Files and third party libraries about animation
    * I researched on lottie files
    * I researched on thirdy party libraries about animation
    * I integrated the related lottie files
    * I developed a code for lottie files
* I created ~5 realistic posts for the presentation and software package
* Reviewing Android app for bugs

</details>
#### a. Code Related Significant Issues:

<details>
<summary> Milestone1: </summary>

* Initialization of Android Studio: https://github.com/bounswe/bounswe2022group1/issues/406
* Sign in page for Android App: https://github.com/bounswe/bounswe2022group1/issues/439
* Signin Page Backend Connection and Design: https://github.com/bounswe/bounswe2022group1/issues/442

</details>
<details>
<summary> Milestone2: </summary>

* Development of Homepage: [Issue #542](https://github.com/bounswe/bounswe2022group1/issues/542)
* Development of new architecture for mobile application: [Issue #639](https://github.com/bounswe/bounswe2022group1/issues/639)
* Making splash screen: [Issue #639](https://github.com/bounswe/bounswe2022group1/issues/639)
* Creating a homepage for application: [Issue #639](https://github.com/bounswe/bounswe2022group1/issues/639)
* Integrating open source codes and libraries that can be used in the application: [Issue #639](https://github.com/bounswe/bounswe2022group1/issues/639)

</details>
<details>
<summary> Final Milestone: </summary>

* Creating Splash Screen: [Issue #919](https://github.com/bounswe/bounswe2022group1/issues/919)
* Searching for 3rd party libraries to make the application interface look more modern: [Issue #922](https://github.com/bounswe/bounswe2022group1/issues/922)
* Design and Creation of Landing Page: [Issue #925](https://github.com/bounswe/bounswe2022group1/issues/925)
* Redesign sign in page: [Issue #927](https://github.com/bounswe/bounswe2022group1/issues/927)
* Redesign sign up page: [Issue #928](https://github.com/bounswe/bounswe2022group1/issues/928)
* Fix landing page: [Issue #929](https://github.com/bounswe/bounswe2022group1/issues/929)
* Fix linking error, set AndroidManifest configurations: [Issue #930](https://github.com/bounswe/bounswe2022group1/issues/930)
* Development of Onboarding Activity: [Issue #932](https://github.com/bounswe/bounswe2022group1/issues/932)
* Set application settings: [Issue #934](https://github.com/bounswe/bounswe2022group1/issues/934)
* Reviewing Android app for bugs: [Issue #937](https://github.com/bounswe/bounswe2022group1/issues/937)
* Developing codes for animation files: [Issue #964](https://github.com/bounswe/bounswe2022group1/issues/964)

</details>
#### a. Management Related Significant Issues:

<details>
<summary> Milestone1: </summary>

* Defining and Creating New Branches For Android App: https://github.com/bounswe/bounswe2022group1/issues/334
* Creating First Android Project and Branch: https://github.com/bounswe/bounswe2022group1/issues/335
* Organized our Kotlin Project folder: https://github.com/bounswe/bounswe2022group1/issues/341
* Android team meeting - Kotlin backend connection: https://github.com/bounswe/bounswe2022group1/issues/385
* Learning Android Studio and Kotlin: https://github.com/bounswe/bounswe2022group1/issues/409
* Meeting with the Android team for milestone1: https://github.com/bounswe/bounswe2022group1/issues/440
* Group meeting with the Android Team: https://github.com/bounswe/bounswe2022group1/issues/445
* Preparation of milestone 1: https://github.com/bounswe/bounswe2022group1/issues/446
* Android mockup and scenario for milestone1: https://github.com/bounswe/bounswe2022group1/issues/455

</details>
<details>
<summary> Milestone2: </summary>

* Customer meeting evaluation: [Issue #503](https://github.com/bounswe/bounswe2022group1/issues/503)
* Milestone 2 objectives for the Android team: [Issue #504](https://github.com/bounswe/bounswe2022group1/issues/504)
* Android Meeting: [Issue #541](https://github.com/bounswe/bounswe2022group1/issues/541)
* Meeting with Android team: [Issue #544](https://github.com/bounswe/bounswe2022group1/issues/544)

</details>
<details>
<summary> Final Milestone: </summary>

* Set application settings: [Issue #934](https://github.com/bounswe/bounswe2022group1/issues/934)
* Creating Mock Data: [Issue #939](https://github.com/bounswe/bounswe2022group1/issues/939)
* Objectives of Android Team for Milestone3: [Issue #941](https://github.com/bounswe/bounswe2022group1/issues/941)
* Research on Lottie Files and third party libraries about animation: [Issue #964](https://github.com/bounswe/bounswe2022group1/issues/964)
* Individiual Report: [Issue #963](https://github.com/bounswe/bounswe2022group1/issues/963)
* Editing android part for final milestone: [Issue #965](https://github.com/bounswe/bounswe2022group1/issues/965)

</details>
**Pull Requests:**

<details>
<summary> Milestone1: </summary>

* Android main - Branch pull request testing: https://github.com/bounswe/bounswe2022group1/pull/420
* Updating budemi_android_main from Android main : https://github.com/bounswe/bounswe2022group1/pull/427
* Adding Android Latest Files to Master : https://github.com/bounswe/bounswe2022group1/pull/436

</details>
<details>
<summary> Milestone2: </summary>

</details>
<details>
<summary> Final Milestone: </summary>

* Adding Android Latest Filest to Master for final milestone : https://github.com/bounswe/bounswe2022group1/pull/943
* Add App Icon to Android : https://github.com/bounswe/bounswe2022group1/pull/826
* Set application configuration settings : https://github.com/bounswe/bounswe2022group1/pull/829
* Add Splash Screen and Onboarding Activity : https://github.com/bounswe/bounswe2022group1/pull/885
* Fix linking error, set AndroidManifest configurations : https://github.com/bounswe/bounswe2022group1/pull/895
* Change Design of Sign in page : https://github.com/bounswe/bounswe2022group1/pull/907
* Change Design of Sign Up Page : https://github.com/bounswe/bounswe2022group1/pull/908
* Add Landing Page : https://github.com/bounswe/bounswe2022group1/pull/912

</details>

**Unit Tests:** I haven't implemented any unit tests.

**Additional Information:** 

<details>
<summary> Milestone1: </summary>

It was difficult to determine in which language and platform we will do the project. My suggestion was to develop in flutter and I had flutter experience, but in the meeting, we decided to develop the project in kotlin and android studio. But since no one knows about kotlin and android studio, I researched courses about kotlin and android studio and shared them with my team.

</details>
<details>
<summary> Milestone2: </summary>

I tried to develop a new architecture for android because the existing application had a lot of bugs and it was prolonging the code development process. Like other groups, a new architecture was needed for a better and more beautiful-looking application, but there was not enough time to migrate all the code to the existing architecture before the presentation. However, I have uploaded my enhancements to the android_main branch.

</details>
<details>
<summary> Final Milestone: </summary>

My friends in android team deleted all branches related to android and opened a new branch. Since I was not asked anything while doing these operations, all the codes that I had developed in milestone 2 were deleted. At the same time, I pushed the codes I developed one after another and the other people in the android team saw that there was a conflict when they made a pull request that they did not update the branches they were working on while developing the code. Instead of resolving Conflict, they preferred to revert my codes. That's why I noticed that my enhancements were deleted and they didn't tell me about it. Still, I opened a new branch called android_final_milestone, all my codes and apk file are located here.

</details>
</details>

<details>
<summary>Kadir Kalkan</summary>

**Member:**
Kadir Kalkan, Group1, Backend, Online Learning Project (OLP) - Budemi, [Personal Page](https://github.com/bounswe/bounswe2022group1/wiki/Kadir-Kalkan)
<details>
<summary>
Milestone1
</summary>


**Responsibilities:** I was responsible for learning how to use Django and dockerize the Django application. After the learning process, my task was dockerizing the Django application. Additionally, I was responsible to learn Django Rest Framework. Besides, one of my tasks was to find a tutorial to implement login, logout, and register functionalities.

**Main Contributions:** Following [this](https://docs.djangoproject.com/en/4.1/intro/tutorial01/) tutorial, I learned how to construct a Django application and developed a basic Django application. I then dockerized this application. I built a Dockerfile and a docker-compose.yml file to dockerize the Django application. Then I presented the dockerized application to my teammates and then we decided to deploy this version of the project. After the dockerization and deployment process to connect the backend to the frontend and android, we decided to use Django Rest Framework. It was my responsibility to add the rest API feature to our application. I have learned how to use the Django Rest Framework and added this feature to our application. After that, we decided to push our project to Github. I created a new Django application with proper application and project names. Then dockerized this application and added the Rest Framework feature. Then we pushed this project to Github. Finally, we had to create login, logout, and register functionalities for our application. For that purpose, we first needed to learn how to implement these functionalities. I searched and tried lots of tutorials to implement these functionalities. Finally, I found [this](https://studygyaan.com/django/django-rest-framework-tutorial-register-login-logout) tutorial and suggested to the backend team to follow this tutorial. We followed this tutorial and implemented login, logout, and register functionalities.

#### a. Code Related Significant Issues:
* Dockerization of application: https://github.com/bounswe/bounswe2022group1/issues/331
* Adding Rest Framework feature to the application : https://github.com/bounswe/bounswe2022group1/issues/343
* Learning Django: https://github.com/bounswe/bounswe2022group1/issues/317
* Implementing register functionality: https://github.com/bounswe/bounswe2022group1/issues/370

#### a. Management Related Significant Issues: 
* Reviewing the project briefing page: https://github.com/bounswe/bounswe2022group1/issues/287
* Creating an Issue Template: https://github.com/bounswe/bounswe2022group1/issues/288
* Deciding which library to use to implement register, login and logout functionalities: https://github.com/bounswe/bounswe2022group1/issues/454


**Pull Requests:** 

* After Implementing register functionality changing some paramater names:https://github.com/bounswe/bounswe2022group1/pull/469
* Individual Contribution report is added: https://github.com/bounswe/bounswe2022group1/pull/479 


 
</details>

<details>
<summary>
Milestone2
</summary>


**Responsibilities:**

- I was responsible for implementing POST method for the learning space endpoint.
- I was responsible for updating API document according to the endpoints I wrote and updated.
- I was responsible for implementing profile page API.
- I was responsible for implementing reset password API.
- I was responsible for fixing email bug for reset password endpoint.
- I was responsible for leave learning space API.
- I was responsible for get enrolled learning spaces API.
- I was responsible for writing unit tests for the endpoints that I implemented.
- I was responsible for reviewing and approving the pull requests of the backend team members.
- I was responsible for reviewing the issues of the backend team members.
- I was responsible for writing API endpoints part of Milestone 2.

**Main Contributions:**

- I implemented POST method for the learning space endpoint.
- I implemented get enrolled learning spaces, leave learning space, profile, forget password endpoints . Profile endpoint provides POST and GET methods. Leave learning space and forget password endpoints only provide POST method.
- I fixed a bug about forget password endpoint. To use this endpoint the given emil should be unique and valid.
- I fixed a bug about profile endpoint. If a user enroll to a learning space after he/she created his/her profile learning space also should be seen in profile page.
- I updated API documentation for the endpoints that I implemented.
- I wrote unit tests for the endpoints that I implemented.
- I reviewed  and approved pull requests of backend team members
- I reviewed  the issues of backend team members
- I created a Postman collection and write API endpoints part of Milestone 2

#### a. Code Related Significant Issues:

* [Create serializer and POST method for LearningSpace model ](https://github.com/bounswe/bounswe2022group1/issues/514) 
* [Profile Page API](https://github.com/bounswe/bounswe2022group1/issues/558) 
* [Reset Password Feature](https://github.com/bounswe/bounswe2022group1/issues/565) 
* [Backend- Unique and Valid Email ](https://github.com/bounswe/bounswe2022group1/issues/567) 
* [Leave Learning Space and Get Enrolled Learning Spaces](https://github.com/bounswe/bounswe2022group1/issues/570) 
* [Unit Tests for APIs ](https://github.com/bounswe/bounswe2022group1/issues/620) 

#### b. Management Related Significant Issues:


* [API documentation for created APIs](https://github.com/bounswe/bounswe2022group1/issues/564) 
* [Individual report](https://github.com/bounswe/bounswe2022group1/issues/664) 
* [API Endpoints Part of Milestone 2](https://github.com/bounswe/bounswe2022group1/issues/665) 
* [Update API Documentation](https://github.com/bounswe/bounswe2022group1/issues/537) 

**Pull Requests:**

* [Change password unit test is added](https://github.com/bounswe/bounswe2022group1/pull/505) 
* [Profile Page](https://github.com/bounswe/bounswe2022group1/pull/554) 
* [Password reset ](https://github.com/bounswe/bounswe2022group1/pull/562) 
* [Bug fix: valid and unique email ](https://github.com/bounswe/bounswe2022group1/pull/566) 
* [Leave learning space and get enrolled learning spaces ](https://github.com/bounswe/bounswe2022group1/pull/569) 
* [Bug Fix: Profile Page Update Learning Spaces ](https://github.com/bounswe/bounswe2022group1/pull/574) 
* [Enrolled learning spaces and leave learning space tests are written](https://github.com/bounswe/bounswe2022group1/pull/634) 
* [Forget Password test ](https://github.com/bounswe/bounswe2022group1/pull/641) 

**Unit Tests:**

* [Enrolled learning spaces and leave learning space tests are written](https://github.com/bounswe/bounswe2022group1/pull/634) 
* [Change password unit test is added](https://github.com/bounswe/bounswe2022group1/pull/505) 
* [Forget Password test ](https://github.com/bounswe/bounswe2022group1/pull/641) 

- I implemented unit tests for reset password
- I implemented unit tests for change password
- I implemented unit tests for ger enrolled learning spaces
- I implemented unit tests for leave learning space

**Additional Information:**
I was in active communication with other teams and implemented the necessary endpoints when there were extra endpoint requests.



</details>

<details>
<summary>
Final Milestone
</summary>

**Responsibilities:**

- I was responsible for adding new fields to learning space model
- I was responsible for implementing taking notes to a content endpoint
- I was responsible for implementing a previously created note edit endpoint
- I was responsible for implementing a get method to retrieve the user id from the username
- I was responsible for adding .env files to the backend project
- I was responsible for changing the type of the image field of the profile model to TextField
- I was responsible for updating the API documentation with new endpoints and changes in existing endpoints
- I was responsible for writing unit tests for the endpoints that I implemented
- I was responsible for implementing the profile page update endpoint
- I was responsible for implementing unit tests for new endpoints
- I was responsible for creating meaningful learning spaces and adding resources to these learning spaces on the deployed application
- I was responsible for fixing the bug in the taking note feature (A user can only see his/her own note)
- I was responsible for writing API Endpoints Part of the Final Milestone
- I was responsible for writing Individual Milestone Report for the Final Milestone
- I was responsible for writing Unit Tests Part of the Final Milestone
- I was responsible for reviewing my backend team member Ege's pull requests and issues. 
-  I was responsible for meeting with my team members to get ready for the Final Milestone presentation 
 
**Main Contributions:**
As a member of the Budemi backend team, I was responsible for a range of tasks that contributed significantly to the success of the application. I implemented several API endpoints, including those for taking and editing notes and updating user profiles. These features were crucial to the functionality and usability of the application. Additionally, I was responsible for debugging and resolving issues, such as the bug that prevented users from seeing other users' notes. I also created meaningful learning spaces and added resources to these learning spaces on the deployed application, which helped us to present a more realistic application. In addition to these implementation tasks, I played a vital role in the review process, providing valuable feedback and guidance on my team member's pull requests and issues. I also contributed to the team's preparation for the final milestone presentation by participating in meetings and collaborating with my teammates. Overall, my contributions were instrumental in the successful development and deployment of the Budemi application.

- I edited learning space model fields as the front-end and mobile teams requested
- I implemented new endpoints such as taking notes, editing notes, getting the user id from the username, and updating the profile page
- I added .env files to the backend project to run the project on different platforms
- I changed the type of the image field of the profile model to TextField because in that way other teams would implement their functionalities easily
- I edited the API documentation with new features for easy understanding of endpoints
- I implemented unit tests for the new endpoints
- I created meaningful learning spaces and added resources to these learning spaces on the deployed application to present our application to the customer more realistic
- I fixed the bug in the taking note feature (A user can only see his/her own note)
- I contributed to the creation of Final Milestone by adding API Endpoints and Unit Tests parts
- I added Individual Milestone Report for the Final Milestone
- I reviewed my backend team member Ege's pull requests and issues
-  I attended project meetings regularly

#### a. Code Related Significant Issues:

* [Edit Notes Feature](https://github.com/bounswe/bounswe2022group1/issues/759)
* [Get Method to Retrieve User ID](https://github.com/bounswe/bounswe2022group1/issues/780)
* [Add an .env File to Backend Django Project](https://github.com/bounswe/bounswe2022group1/issues/834)
* [Profile Page Update](https://github.com/bounswe/bounswe2022group1/issues/845)
* [Unit Tests for APIs ](https://github.com/bounswe/bounswe2022group1/issues/620)
* [Takin Notes Feature ](https://github.com/bounswe/bounswe2022group1/issues/744)


#### b. Management Related Significant Issues:


* [Create Learning Spaces and Add Resources](https://github.com/bounswe/bounswe2022group1/issues/944)
* [Update API documentation With New Features ](https://github.com/bounswe/bounswe2022group1/issues/844)
* [API Endpoints Part of the Final Milestone](https://github.com/bounswe/bounswe2022group1/issues/952)
* [Individual Milestone Report ](https://github.com/bounswe/bounswe2022group1/issues/953)
* [Unit Tests Part of the Final Milestone](https://github.com/bounswe/bounswe2022group1/issues/954)

**Pull Requests:**

* [Edit learning space model fields as required by frontend and mobile team](https://github.com/bounswe/bounswe2022group1/issues/742)
* [Get Method to get user id from username](https://github.com/bounswe/bounswe2022group1/pull/779)
* [Connect Django project with env file](https://github.com/bounswe/bounswe2022group1/pull/789)
* [Edit note feature is created. Patch method is implemented in noteAPIview](https://github.com/bounswe/bounswe2022group1/pull/770)
* [Patch method to update profile is implemented](https://github.com/bounswe/bounswe2022group1/pull/838)
* [Currently, a user can see all notes, but a user can only see his/her own note. I fixed this bug](https://github.com/bounswe/bounswe2022group1/pull/869)

**Unit Tests:**
Unit tests are an essential part of the software development process, and are particularly important for the backend of our application Budemi. By writing unit tests for the backend, we can verify that the code is doing what it's supposed to do and that it is handling edge cases and error conditions correctly. This can help us catch bugs early on and prevent them from becoming more serious issues down the line. In addition, unit tests can make it easier to maintain and update the backend code over time, as we can use them to ensure that changes don't break any existing functionality. Overall, unit tests are an important tool for ensuring the quality and reliability of the backend of our application, and are well worth the effort to implement.

- I implemented unit tests for the profile endpoint
- I implemented unit tests for the note endpoint
- I implemented unit tests for the getting user id endpoint

* [Unit tests for profile page, taking notes feature and getting user id](https://github.com/bounswe/bounswe2022group1/pull/849)
* [Unit test for profileApiView patch method is implemented](https://github.com/bounswe/bounswe2022group1/pull/860)


**Additional Information:**
Despite facing the challenge of losing one of our team members to the front-end team, the back-end team was able to successfully implement all of the planned functionalities for the Budemi application.  Despite the setbacks, our backend team (me and Ege) was able to stay focused and motivated and was able to deliver a high-quality product on time. This achievement is a testament to the team's dedication and hard work and is a testament to the team's ability to adapt and overcome challenges. Additionally, I was in active communication with front-end and mobile teams and provided the necessary endpoints when they requested them.

</details>
</details>



<details>
<summary>Hüseyin Seyyid KAPLAN</summary>

**Member:** 

<details>
<summary>Milestone 1</summary>

**Responsibilities:** 
* Learning how to use React.js
* Designing and implementing authentication pages: signin and signup
* Showing the structure and how to install our authentication pages to teammates
* Reviewing the changes that are made by my teammates

**Main Contributions:** 
* Determining which tools to use while doing the project. 
* I have implemented authentication pages for our learning space. 
* I enabled the user to login by sending a request to the back-end. 
* I opened issues for my progress and tasks, made pull request for my own changes. 
* I also solved the conflicts while merging two branches. 
* I opened new branch to develop more stable codes. 
* I added label to ease opening an issue. 
* I met with my teammates to show up my changes on code several times.

#### a. Code Related Significant Issues:

* [Creating an Authentication Page with React.js](https://github.com/bounswe/bounswe2022group1/issues/336)
* [Reorganizing Code Structure According to Last Changes](https://github.com/bounswe/bounswe2022group1/issues/392)
* [Checking the Pull Request of react-authentication-page](https://github.com/bounswe/bounswe2022group1/issues/466)

#### b. Management Related Significant Issues:

* [Request to use Issue Panel](https://github.com/bounswe/bounswe2022group1/issues/361)
* [Permission Request for Pushing Commits to GitHub](https://github.com/bounswe/bounswe2022group1/issues/363)
* [We need a label named 'Meeting'](https://github.com/bounswe/bounswe2022group1/issues/390)
* [Reviewing the Issues](https://github.com/bounswe/bounswe2022group1/issues/463)


**Pull Requests:** 

* [React authentication page](https://github.com/bounswe/bounswe2022group1/pull/395)

**Additional Information:**
I had some problems because I participated this group newly and also I had health issues during last 3 weeks. I came from behind of my teammates and I may caused some lack of communication issues. So, to prevent this I took the communication responsibility behalf of frontend team both in teammate's issues and other teams' (android, backend) issues in our project group.


</details>

<details>
<summary>Milestone 2</summary>

**Responsibilities:** 
* To develop Learning Space page with its contents
* Reviewing the changes that are made by my teammates
* Participating and setting meetings

**Main Contributions:**
* I have implemented basic template of learning space detail page.
* I opened issues for my progress and tasks, made pull request for my own changes.
* I also solved the conflicts while merging two branches. 
* I opened new branch to develop more stable codes.
* I added label to ease opening an issue. 
* I met with my teammates to show up my changes on code several times.


#### a. Code Related Significant Issues:
* Checking the Pull Request of react-authentication-page [#466](https://github.com/bounswe/bounswe2022group1/issues/466)
* Addition of New Branches [#523](https://github.com/bounswe/bounswe2022group1/issues/523)
* Learning Space Detail Page Design [#530](https://github.com/bounswe/bounswe2022group1/issues/530)
* Backend API Documents View [#617](https://github.com/bounswe/bounswe2022group1/issues/617)

#### b. Management Related Significant Issues:
* Meeting for Learning Space Page Design [#522](https://github.com/bounswe/bounswe2022group1/issues/522)
* Meeting for Milestone 2 Tasks [#626](https://github.com/bounswe/bounswe2022group1/issues/626)
* Group Review (Milestone 2) Responsibilities and Summary of Individual Work [#672](https://github.com/bounswe/bounswe2022group1/issues/672)

**Pull Requests:** 
* Adding addcontent dropdown and join button [PR #612](https://github.com/bounswe/bounswe2022group1/pull/612)

**Unit Tests:** I haven't implemented any unit tests.

**Additional Information:** After the Milestone 1, I decided to take more active role on project development on frontend side. I pioneered to set meetings and until a certain point we went well with our team but after that I couldn't manage my tasks because of accumulation of other school related responsibilities. I will focus on my deficiencies and develop rational solutions to overcome such issues.

</details>
<details>
<summary>Milestone 3</summary>

**Responsibilities:** 
* To develop Learning Space detail page
* Reviewing the changes that are made by my teammates
* Participating and setting meetings
* Learning how to use Next.js
* Checking and merging PR's from teammates

**Main Contributions:**
* I have implemented learning space detail page with its endpoints.
* I opened issues for my progress and tasks, made pull request for my own changes.
* I also solved the conflicts while merging two branches. 
* I opened new branch to develop more stable codes.
* I added label to ease opening an issue. 
* I met with my teammates to show up my changes on code several times.

#### a. Code Related Significant Issues:
* Completing Missing Tasks After Milestone 2 [#681](https://github.com/bounswe/bounswe2022group1/issues/681)
* Reviewing & Merging Pull Request [#685](https://github.com/bounswe/bounswe2022group1/issues/685)
* Reviewing & Merging Pull Request [#688](https://github.com/bounswe/bounswe2022group1/issues/688)
* Reviewing and Merging Pull Request [#797](https://github.com/bounswe/bounswe2022group1/issues/797)
* Adding 'upvote' Feature for a Learning Space [#798](https://github.com/bounswe/bounswe2022group1/issues/798)
* Fixing 'join' Button for a Learning Space [#801](https://github.com/bounswe/bounswe2022group1/issues/801)
* Fixing 'Undefined' Bug in Resource Page [#935](https://github.com/bounswe/bounswe2022group1/issues/935)
* Checking PR and Merging Frontend Branch to Master [#938](https://github.com/bounswe/bounswe2022group1/issues/938)


#### b. Management Related Significant Issues:
* Meeting with Kamil to Shape Our Roadmap [#682](https://github.com/bounswe/bounswe2022group1/issues/682)
* Creating Learning Space [#765](https://github.com/bounswe/bounswe2022group1/issues/765)
* Reviewing Issues [#802](https://github.com/bounswe/bounswe2022group1/issues/802)
* Updating README File for Instructions of Installing Dependencies [#881](https://github.com/bounswe/bounswe2022group1/issues/881)
* Testing Latest Version of Frontend App [#926](https://github.com/bounswe/bounswe2022group1/issues/926)
* Editing Wikipage for Weekly Individual Works [#946](https://github.com/bounswe/bounswe2022group1/issues/946)

**Pull Requests:** 
* Update group_milestone_review.md [#677](https://github.com/bounswe/bounswe2022group1/pull/677)
* Summary of work in tabular format is added [#678](https://github.com/bounswe/bounswe2022group1/pull/678)
* GitHub Issue Templates [#680](https://github.com/bounswe/bounswe2022group1/pull/680)
* Some of Missing Functionalities Added to Space's Detail Page [#700](https://github.com/bounswe/bounswe2022group1/pull/700)
* Revert "Some of Missing Functionalities Added to Space's Detail Page" [#701](https://github.com/bounswe/bounswe2022group1/pull/701)
* Clicking Twice Bug Resolved [#933](https://github.com/bounswe/bounswe2022group1/pull/933)
* Instructions of Frontend App Dependencies Updated [#889](https://github.com/bounswe/bounswe2022group1/pull/889)

**Unit Tests:** I haven't implemented any unit tests.

**Additional Information:** I completed my tasks better than past two milestones. This is a nice step for me.
</details>

</details>


<details>
<summary>Kamil Korkut</summary>

**Member:** Kamil Korkut, Group 1, Front-end Team, Online Learning Project (OLP), [Personal Page](https://github.com/bounswe/bounswe2022group1/wiki/Kamil-Korkut)

### Responsibilities:
**Milestone 1**
* I was responsible for implementing form validations for sign-in and sign-up pages.
* I was responsible for designing and implementing the forgot password page.
* I was responsible for reviewing issues.

**Milestone 2**
* I was responsible for implementing the dropdown menu for adding content on the learning space page, and connecting it to the add content api.
* I was responsible for implementing the join button on the learning space page, and connecting it to the enroll api.
* I was responsible for reviewing issues of the team members.

**Final Milestone**
* I was responsible for creating the learning space page.
* I was responsible for connecting learning space page to the learning space api.
* I was responsible for displaying learning space name on the learning space page.
* I was responsible for displaying learning space create date on the learning space page.
* I was responsible for displaying learning space tag on the learning space page.
* I was responsible for displaying learning space description on the learning space page.
* I was responsible for displaying learning space members as a list on the learning space page.
* I was responsible for adding an add resource button on the learning space page.
* I was responsible for creating the add resource page.
* I was responsible for implementing a markdown editor in the resource page.
* I was responsible for connecting add resource page to the add resource api.
* I was responsible for adding a join button on the learning space page.
* I was responsible for connecting join button to the join learning space api.
* I was responsible for adding a favorite button on the learning space page.
* I was responsible for connecting favorite button to the favorite learning space api.
* I was responsible for adding an unfavorite button on the learning space page.
* I was responsible for connecting unfavorite button to the unfavorite learning space api.
* I was responsible for implementing a logic to display the favorite button if current user is not favorited the learning space, and to display the unfavorite button if current user is favorited the learning space.
* I was responsible for reviewing my friends’ issues.



### Main Contributions:
**Milestone 1**
* I have implemented form validations to sing-in and sign-up pages.
* I have designed and implemented the forgot password page.
* I have reviewed some issues.

**Milestone 2**
* I have implemented the add content dropdown menu on the learning space page.
* I have implemented the join button and its functionality.
* I have attended some of the front-end team meetings.
* I have reviewed some of the issues of the team members.

**Final Milestone**
* I have implemented the learning space page.
* I have implemented connecting learning space page to the learning space api.
* I have implemented displaying learning space name on the learning space page.
* I have implemented displaying learning space create date on the learning space page.
* I have implemented displaying learning space tag on the learning space page.
* I have implemented displaying learning space description on the learning space page.
* I have implemented displaying learning space members as a list on the learning space page.
* I have implemented an add resource button on the learning space page.
* I have implemented the add resource page.
* I have implemented a markdown editor in the resource page.
* I have implemented connecting add resource page to the add resource api.
* I have implemented a join button on the learning space page.
* I have implemented connecting join button to the join learning space api.
* I have implemented a favorite button on the learning space page.
* I have implemented connecting favorite button to the favorite learning space api.
* I have implemented an unfavorite button on the learning space page.
* I have implemented connecting unfavorite button to the unfavorite learning space api.
* I have implemented a logic to display the favorite button if current user is not favorited the learning space, and to display the unfavorite button if current user is favorited the learning space.
* I have reviewed my friends’ issues.


### Code Related Significant Issues:
**Milestone 1**
* Frontend: Form Validation: [#396](https://github.com/bounswe/bounswe2022group1/issues/396)
* Frontend: Creating Forgot Password Page: [#399](https://github.com/bounswe/bounswe2022group1/issues/399)

**Milestone 2**
* Learning Space Detail Page Design [#530](https://github.com/bounswe/bounswe2022group1/issues/530)
* Frontend - Add content and Join [#563](https://github.com/bounswe/bounswe2022group1/issues/563)
* Frontend: Connecting the join button to the enroll api [#611](https://github.com/bounswe/bounswe2022group1/issues/611)
* Frontend: Add Content Dropdown Popup [#631](https://github.com/bounswe/bounswe2022group1/issues/631)

**Final Milestone**
* Missing tasks of milestone 2 [#683](https://github.com/bounswe/bounswe2022group1/issues/683)
* Frontend: Add content functionality [#687](https://github.com/bounswe/bounswe2022group1/issues/687)
* Frontend: Changing "content" to "resource" on the learning space page [#723](https://github.com/bounswe/bounswe2022group1/issues/723)
* Frontend: Displaying Members on the Learning Space Page [#724](https://github.com/bounswe/bounswe2022group1/issues/724)
* Frontend: Change Add Resource Functionality [#725](https://github.com/bounswe/bounswe2022group1/issues/725)
* Frontend: Add Markdown Resource [#751](https://github.com/bounswe/bounswe2022group1/issues/751)
* Frontend: Add Favorite and Unfavorite Functionalities [#792](https://github.com/bounswe/bounswe2022group1/issues/792)
* Frontend: Display all LS info [#831](https://github.com/bounswe/bounswe2022group1/issues/831)



### Management Related Significant Issues:
**Milestone 1**
* Updating Personal Wiki Page [#310](https://github.com/bounswe/bounswe2022group1/issues/310)
* Kamil Korkut - Individual Contribution Report [#461](https://github.com/bounswe/bounswe2022group1/issues/461)

**Milestone 2**
* Editing my part of the individual report [#662](https://github.com/bounswe/bounswe2022group1/issues/662)
* Reviewed: [#530](https://github.com/bounswe/bounswe2022group1/issues/530), [PR#327](https://github.com/bounswe/bounswe2022group1/issues/327)

**Final Milestone**
* Meeting with Kamil to Shape Our Roadmap [#682](https://github.com/bounswe/bounswe2022group1/issues/682)


### Pull Requests:
**Milestone 1**
* React authentication page [PR #395](https://github.com/bounswe/bounswe2022group1/pull/395)

**Milestone 2**
* adding addcontent dropdown and join button [PR #612](https://github.com/bounswe/bounswe2022group1/pull/612)

**Final Milestone**
* learning space page is added [PR #684](https://github.com/bounswe/bounswe2022group1/pull/684)
* add content functionality is added [PR #686](https://github.com/bounswe/bounswe2022group1/pull/686)
* resource functionality and displaying members on learning space improved [PR #726](https://github.com/bounswe/bounswe2022group1/pull/726)
* delete .next folder and update next.config [PR #833](https://github.com/bounswe/bounswe2022group1/pull/833)
* add description display [PR #914](https://github.com/bounswe/bounswe2022group1/pull/914)


### Unit Tests:
We have not written any unit test.


</details>


<details>
<summary>Ömer ÖZDEMİR</summary>

**Member:** Ömer Özdemir, Group 1, Android Team, Online Learning Project (OLP), [Personal Page](https://github.com/bounswe/bounswe2022group1/wiki/%C3%96mer-%C3%96zdemir)

**Responsibilities:** 
* I was responsible for attending to the all Problem Sessions, Group Meetings, Android Meetings.
* I was responsible for introducing template design for Android app.
* I was responsible for introducing new UI for Android.
* I was responsible for improving UX for Android.
* I was responsible for determining objectives for Milestone3 for Android.
* I was responsible for distribution of the work to be done each member (Who should do Learning Space Stage1,2,3 etc.).
* I was responsible for making our design consistent with front-end.
* I was responsible for reviewing my team members' issues and pull-requests.
* I was responsible for reviewing my team member's work.
* I was responsible for hands-on testing on Android.
* I was responsible for arranging meetings with my team members in Android.
* I was responsible for detecting and fixing bugs on Android
* I was responsible for filling Android related things in Milestone 3
* I was responsible for sync of Android with back-end and front-end
* I was responsible for studying and showing Android in Milestone 3 Customer Demo
* I was responsible for everything related to Learning Space 2 (The menu page)
  * I was responsible for finding icon, text, clicking on functionality for resources in Learning Space 2.
    * I was responsible for listing all resources in Learning Space 2.
    * I was responsible for showing the owner of the resource in Learning Space 2.
    * I was responsible for showing the number of up votes of the resource in Learning Space 2.
  * I was responsible for finding icon, text, clicking on functionality for enroll in Learning Space 2.
  * I was responsible for finding icon, text, clicking on functionality for leave in Learning Space 2.
  * I was responsible for finding icon, text, clicking on functionality for members in Learning Space 2.
    * I was responsible for listing all members of Learning Space 2.
  * I was responsible for finding icon, text, clicking on functionality for add favorite in Learning Space 2.
  * I was responsible for finding icon, text, clicking on functionality for remove favorite in Learning Space 2.
  * I was responsible for finding icon, text, clicking on functionality for add resource in Learning Space 2.
    * I was responsible for design and implementation of add resource page.
  * I was responsible for changing the design when user enrolls in Learning Space 2.
  * I was responsible for changing the design when user leaves Learning Space 2.
* I was responsible for everything related to Learning Space 3 (The resource page)
  * I was reponsible for supporting markdown text in resource page.
  * I was responsible for listing the resource in Learning Space Stage 3.
  * I was responsible for design of bottom sheet layout in Learning Space 3.
  * I was responsible for implementation of bottom sheet layout in Learning Space 3.
  * I was responsible for showing the owner of content at the bottom in Learning Space 3.
  * I was responsible for showing say something at discussion part in Learning Space 3.
  * I was responsible for finding icon,text,clicking on functionality of read in Learning Space 3.
  * I was responsible for showing the number of up votes in bottom sheet layout in Learning Space 3.
  * I was responsible for finding icon, text, clicking on functionality of notes in Learning Space 3.
  * I was responsible for finding icon,text, clicking on functionality of discussion in Learning Space 3.
  * I was responsible for implementation of posting discussion in Learning Space 3.
  * I was responsible for listing all discussion in Learning Space Stage 3.
  * I was responsible for finding icon,text, clicking on functionality of edit for note in Learning Space 3.
  * I was responsible for finding icon,text, clicking on functionality of edit for resource in Learning Space 3.
  * I was responsible for finding icon,text,clicking on functionality for up vote in Learning Space 3.
  * I was responsible for finding icon,text,clicking on functionality for down vote in Learning Space 3.
* I was responsible for everything related to profile page except uploading image
  * I was responsible for introducing new UI for profile page.
  * I was responsible for showing the profile photo of the user.
  * I was responsible for showing the user id of the user.
  * I was responsible for showing the enrolled courses of the user.
  * I was responsible for the clicking on functionality of enrolled courses of the user
  * I was responsible for showing the e-mail of the user
  * I was responsible for showing about me of the user
  * I was responsible for icon,text,clicking on functionality of change password and edit profile
* I was responsible for introducing Marquee Text in home page.
* I was responsible for fixing typos in Android.
* I was responsible for everything related to sign-in page
* I was responsible for everything related to sign-up page
* I introduced model-service-view pattern into our android repository.
* I introduced retrofit library into our android repository.
* I introduced new button design into our android repository.
* I introduced new font styles into our android repository.
* I changed all fonts in Android app to new ones mentioned just above
* I was responsible for adding mock resource for the presentation
* I was responsible for creating mock learning spaces for the presentation

**Main Contributions:** 
### Milestone 1
* I have implemented sign-up page for Android.
* I introduced retrofit library for our use from now on for api requests. 
* I introduced nice front-end designs to the team for our own use from now on.
* I introduced model-service-view pattern into our android repository.
* I participated in writing the android mockup scenario for milestone 1.
* I participated into the all group meetings both Android and overall team.
* I reviewed my team member's work.
* I solved my team member's problems that they encounter in Android Studio.
* I introduced Android label to our repository.

### Milestone 2
* I have implemented Learning Space Stage 2,3, listing all learning spaces and reset password api infrastructure for Android.
* Me and Osman figured out how to send post request with header. 
* I participated into the all group meetings both Android and overall team.
* I reviewed my team member's work.
* I solved my team member's problems that they encounter in Android Studio.
### Milestone 3
* Everything related to UI/UX improvement of Android app
* Everything related to Learning Space 2 (The menu page)
* Everything related to Learning Space 3 (The resource page)
* Everything related to sign-in page
* Everything related to sign-up page
* Everything related to profile page except uploading image
* Everything related to management of Android app
* Reviewing Team member's work and giving feedback.
* Reviewing Team member's work and fixing bugs their bugs.
* Studying and Presenting Android app in Customer Demos.


#### a. Code Related Significant Issues:
### Milestone 1
* Final design of sign-up page: https://github.com/bounswe/bounswe2022group1/issues/360
* Android Sign-up page - Message disappears after 2000ms: https://github.com/bounswe/bounswe2022group1/issues/388
* Android Sign-up page back-end connection: https://github.com/bounswe/bounswe2022group1/issues/384
* Sign-in and Sign-up pages for Android Application: https://github.com/bounswe/bounswe2022group1/issues/333

### Milestone 2
* Android API Infrastructure for back-end APIs: https://github.com/bounswe/bounswe2022group1/issues/623
* Learning Space Stage 3 functionality is fully implemented. : https://github.com/bounswe/bounswe2022group1/issues/622
* Learning Space Stage 2 Functionality is implemented.: https://github.com/bounswe/bounswe2022group1/issues/621
* Add Content design is implemented.: https://github.com/bounswe/bounswe2022group1/issues/619
* Add Content functionality is implemented: https://github.com/bounswe/bounswe2022group1/issues/618
* Leave Button Functionality is implemented: https://github.com/bounswe/bounswe2022group1/issues/615
* Bug fix for profile page: https://github.com/bounswe/bounswe2022group1/issues/543
* Design of third phase of learning space: https://github.com/bounswe/bounswe2022group1/issues/521
* Design of second phase of learning space: https://github.com/bounswe/bounswe2022group1/issues/520
* Reviewing Osman's Work (The navigation bar): https://github.com/bounswe/bounswe2022group1/issues/519

### Milestone 3
Week10: [Android: Header Authorization Parameter](https://github.com/bounswe/bounswe2022group1/issues/650)<br>
Week10: [Introducing Jetpack library for Android app ](https://github.com/bounswe/bounswe2022group1/issues/652)<br>
Week10: [New Button design and some configuration changes](https://github.com/bounswe/bounswe2022group1/issues/690)<br>
Week10: [Design improvement for Android](https://github.com/bounswe/bounswe2022group1/issues/692)<br>
Week11: [Learning Space Resource and Members new design](https://github.com/bounswe/bounswe2022group1/issues/695)<br>
Week11: [Learning Space Menu is created.](https://github.com/bounswe/bounswe2022group1/issues/694)<br>
Week11: [Redesign of profile page](https://github.com/bounswe/bounswe2022group1/issues/705)<br>
Week11: [Sign-in and Sign-up design changes are made](https://github.com/bounswe/bounswe2022group1/issues/706)<br>
Week11: [Profile page enrolled learning spaces is seen](https://github.com/bounswe/bounswe2022group1/issues/713)<br>
Week11: [Bug fix for sign-up and forgot-password pages](https://github.com/bounswe/bounswe2022group1/issues/715)<br>
Week11: [Resource page new design is introduced. ](https://github.com/bounswe/bounswe2022group1/issues/716)<br>
Week11: [Resource (Notes,Discussion,Resource,Edit) functionality is done ](https://github.com/bounswe/bounswe2022group1/issues/721)<br>
Week12: [Resize of creating discussing post](https://github.com/bounswe/bounswe2022group1/issues/722)<br>
Week12: [Resource page bottom bar becomes shorter and save functionality is added](https://github.com/bounswe/bounswe2022group1/issues/736)<br>
Week12: [Resource listing owner and votes is shown](https://github.com/bounswe/bounswe2022group1/issues/738)<br>
Week12: [Add/Remove favorite is added.](https://github.com/bounswe/bounswe2022group1/issues/739)<br>
Week12: [Welcome to budemi text in homepage is made sliding](https://github.com/bounswe/bounswe2022group1/issues/740)<br>
Week12: [UI/UX improvement on resource page.](https://github.com/bounswe/bounswe2022group1/issues/745)<br>
Week12: [Bug fix for profile page](https://github.com/bounswe/bounswe2022group1/issues/747)<br>
Week12: [Markdown is supported in resource page](https://github.com/bounswe/bounswe2022group1/issues/752)<br>
Week12: [Profile page image back-end connection is made](https://github.com/bounswe/bounswe2022group1/issues/755)<br>
Week12: [Add favorite back-end connection is made](https://github.com/bounswe/bounswe2022group1/issues/762)<br>
Week12: [Remove favorite back-end connection is made](https://github.com/bounswe/bounswe2022group1/issues/763)<br>
Week12: [User from id back-end infrastructure is made](https://github.com/bounswe/bounswe2022group1/issues/764)<br>
Week12: [Api connection for getting all notes in resource is made](https://github.com/bounswe/bounswe2022group1/issues/777)<br>
Week12: [Editting note back-end connection is made ](https://github.com/bounswe/bounswe2022group1/issues/781)<br>
Week12: [Creating a note back-end connection is made](https://github.com/bounswe/bounswe2022group1/issues/782)<br>
Week12: [Content edit back-end connection is made](https://github.com/bounswe/bounswe2022group1/issues/783)<br>
Week12: [Implementation of upvote/downvote in resource page](https://github.com/bounswe/bounswe2022group1/issues/810)<br>




#### a. Management Related Significant Issues:
Week2: [Meeting with the Android team](https://github.com/bounswe/bounswe2022group1/issues/311)<br>
Week2: [Initialization of Android Studio](https://github.com/bounswe/bounswe2022group1/issues/316)<br>
Week4: [Review of Sync of Android app](https://github.com/bounswe/bounswe2022group1/issues/346)<br>
Week4: [Meeting with the Android team for milestone1](https://github.com/bounswe/bounswe2022group1/issues/356)<br>
Week5: [Meeting with the Android team](https://github.com/bounswe/bounswe2022group1/issues/385)<br>
Week5: [Another Meeting with the Android team](https://github.com/bounswe/bounswe2022group1/issues/386)<br>
Week5: [Android mockup and scenario for milestone1](https://github.com/bounswe/bounswe2022group1/issues/455)<br>
Week6: [Milestone 2 objectives for the Android team ](https://github.com/bounswe/bounswe2022group1/issues/504)<br>
Week7: [Android meeting 20.11.2022](https://github.com/bounswe/bounswe2022group1/issues/516)<br>
Week8: [Android meeting](https://github.com/bounswe/bounswe2022group1/issues/544)<br>
Week9: [Android preparing for milestone2](https://github.com/bounswe/bounswe2022group1/issues/616)<br>
Week9: [Meeting with Back-end Team ](https://github.com/bounswe/bounswe2022group1/issues/625)<br>
Week9: [Budemi android version for milestone 2 is completed. ](https://github.com/bounswe/bounswe2022group1/pull/632)<br>
Week9: [Milestone2 and Milestone3 folders were missing. Pull-request.](https://github.com/bounswe/bounswe2022group1/pull/642)<br>
Week10: [Group Review and UI/UX Android for Milestone2.](https://github.com/bounswe/bounswe2022group1/issues/643)<br>
Week10: [Objectives for Android Team until Milestone3](https://github.com/bounswe/bounswe2022group1/issues/689)<br>
Week11: [Upvote and Unvote functionality is needed.](https://github.com/bounswe/bounswe2022group1/issues/697)<br>
Week11: [Edit resource functionality is needed.](https://github.com/bounswe/bounswe2022group1/issues/698)<br>
Week11: [Taking notes functionality is needed.](https://github.com/bounswe/bounswe2022group1/issues/699)<br>
Week12: [Deliverables for Milestone3](https://github.com/bounswe/bounswe2022group1/pull/843)<br>
Week13: [Milestone3: Group Review](https://github.com/bounswe/bounswe2022group1/issues/948)<br>
Week13: [Milestone 3: Scenario and Mockup for Android](https://github.com/bounswe/bounswe2022group1/issues/957)

**Pull Requests:**<br>
### Milestone 1
* Budemi android main: https://github.com/bounswe/bounswe2022group1/pull/397
* Bug fix for user logout (user_token is set to "") : https://github.com/bounswe/bounswe2022group1/pull/452
* Milestone1 individual .md files are added : https://github.com/bounswe/bounswe2022group1/pull/451

### Milestone 2
* Api connection for GetContent, AddContent and Enroll is made - https://github.com/bounswe/bounswe2022group1/pull/584
* Learning Space Add Content is done - https://github.com/bounswe/bounswe2022group1/pull/592
* learningSpace2, topic click lands content page - https://github.com/bounswe/bounswe2022group1/pull/596
* API connection for various endpoints is done. - https://github.com/bounswe/bounswe2022group1/pull/603
* New back-end connections for android and some bug fixes - https://github.com/bounswe/bounswe2022group1/pull/605
* Discussion is fully completed. Some design changes for learning space is made - https://github.com/bounswe/bounswe2022group1/pull/610
* Some design changes for add content - https://github.com/bounswe/bounswe2022group1/pull/624
* Budemi android version for milestone 2 is completed. - https://github.com/bounswe/bounswe2022group1/pull/632
  * Reviewing Osman's change password PR - [PR #568](https://github.com/bounswe/bounswe2022group1/pull/568) 
  * Reviewing Osman's Change Password and Learning Spaces PR - [PR #593](https://github.com/bounswe/bounswe2022group1/pull/593) 
  * Reviewing Osman's Android: Members parameters passed for learning space PR- [PR #597](https://github.com/bounswe/bounswe2022group1/pull/597) 
  * Reviewing Osman's bug fix PR - [PR #598](https://github.com/bounswe/bounswe2022group1/pull/598) 
  * Reviewing Ahmet's Android dev ahmet, profile page changes PR - [PR #599](https://github.com/bounswe/bounswe2022group1/pull/599)
  * Reviewing Osman's Forgot password page implemented PR - [PR #606](https://github.com/bounswe/bounswe2022group1/pull/606)
  * Reviewing Osman's LS Search Implemented PR - [PR #627](https://github.com/bounswe/bounswe2022group1/pull/627)

### Milestone 3
[Milestone3 deliverables](https://github.com/bounswe/bounswe2022group1/pull/843)<br>
[Up vote and down vote functionality is implemented](https://github.com/bounswe/bounswe2022group1/pull/809)<br>
[Notes api connection is made](https://github.com/bounswe/bounswe2022group1/pull/803)<br>
[Note and Content api connections are made](https://github.com/bounswe/bounswe2022group1/pull/776)<br>
[Profile page image and more back-end connection is made](https://github.com/bounswe/bounswe2022group1/pull/758)<br>
[UI/UX improvement on resource page and Markdown support.](https://github.com/bounswe/bounswe2022group1/pull/746)<br>
[Resource and resource listing update for better UX.](https://github.com/bounswe/bounswe2022group1/pull/737)<br>
[Resource page new design is introduced](https://github.com/bounswe/bounswe2022group1/pull/717)<br>
[Profile Page enrolled courses are seen and redirected](https://github.com/bounswe/bounswe2022group1/pull/714)<br>
[Sign-in and Sign-up design changes](https://github.com/bounswe/bounswe2022group1/pull/708)<br>
[Profile page new design is introduced. ](https://github.com/bounswe/bounswe2022group1/pull/704)<br>
[Design improvement for Android app is done.](https://github.com/bounswe/bounswe2022group1/pull/693)<br>
[New Button design and some config changes](https://github.com/bounswe/bounswe2022group1/pull/691)<br>
[Jetpack Library configuration for Android](https://github.com/bounswe/bounswe2022group1/pull/679)<br>




**Unit Tests:**
We haven't written any unit test. Since UI/UX testing is done via human computer interaction and back-end already written unit-tests for their apis, we have done it manually for all possible cases.

**Additional Information:**<br>
It was my and other android team members' first time dealing with Kotlin. Since Kotlin is a compiled language not an interpreted one, it is hard to develop apps in a short amount of time. We had tough times through the development process of this project. As a good side, I am now at a nice level of developing android applications by using Kotlin though I don't prefer it. However, we failed to implement annotations functionality no matter how hard we try. This mainly because of we are not familiar with Kotlin and its tools. Another possible factor is that we started as 4 people on android team, but at the end of the day we were 2 people. Maybe, we could have managed the process better and devoted more time to implement annotations. On the other hand, we have improved our UI and UX a lot since the Milestone 2. These improvements were so satisfying for us. Besides these technical difficulties, developing a software product with other team members gave me lots of ideas about my future career. I learnt a lot about working with a team, its difficulties and advantages. To sum up, it was tough and enlightening process, and I am as thankful as I am exhausted.




</details>

<details>
<summary>Ece SARKIN</summary>

**Member:** Ece Sarkın, Group 1, Online Learning Project (OLP), [Personal Page](https://github.com/bounswe/bounswe2022group1/wiki/Ece-Sarkın)

<details>
<summary>Milestone 1</summary>



**Responsibilities:** 
* I was responsible for sharing meeting notes with my team.  
* I was responsible for designing and implementing the profile page on Web.  
* I was responsible for creating Milestone 1 report outline.
* I was responsible for creating the project plan for the Front-end team.
I have attended Lectures, Problem Sessions, all the team meetings and frontend team meetings.  



**Main Contributions:** 
* I have uploaded each week's meeting notes on our Wiki.
* I have designed and implemented the profile page of the Web application.
* I have created an outline for Customer Milestone 1 report.
* I have revised last semester's Use case diagram.
* I have reviewed my friends' issues.


#### a. Code Related Significant Issues:
* Profile page: [#450](https://github.com/bounswe/bounswe2022group1/issues/450)

#### a. Management Related Significant Issues: 
* Review Use case [#292](https://github.com/bounswe/bounswe2022group1/issues/292)
* Meeting notes  [#291](https://github.com/bounswe/bounswe2022group1/issues/291), [#325](https://github.com/bounswe/bounswe2022group1/issues/325), [#326](https://github.com/bounswe/bounswe2022group1/issues/326), [#400](https://github.com/bounswe/bounswe2022group1/issues/400)
* Frontend project plan [#458](https://github.com/bounswe/bounswe2022group1/issues/458)
* Customer Milestone 1 report outline [#401](https://github.com/bounswe/bounswe2022group1/issues/401)


**Pull Requests:** 
* Profile page [PR #449](https://github.com/bounswe/bounswe2022group1/pull/449)
</details>

<details>
<summary>Milestone 2</summary>

**Responsibilities:** 
* I was responsible for implementing the Content detail page for Web.
* I was responsible for implementing the Discussion section on the Content page.
* I was responsible for presenting the Web application to the customer.
* I was responsible for opening a new AWS account. (But we haven't used it.)
* I was responsible for reviewing other team members' work.

**Main Contributions:** 
* I have implemented the Content (of a Learning space) page for Web. 
* I have reviewed other team members' work.
* I have participated in designing the flow and routing of pages during meetings.
* I have participated in designing the visual outlines of the Learning Space and Contents pages.
* I have attended all group meetings and front-end team meetings.
* I performed the customer demo on 06.12.2022.

#### a. Code Related Significant Issues:
* Frontend: Implement Contents page (static) [#525](https://github.com/bounswe/bounswe2022group1/issues/525)
* Frontend: Re-implementation of Contents page with API calls and Discussion component [Issue #589](https://github.com/bounswe/bounswe2022group1/issues/589)
* Reviewed: [#578](https://github.com/bounswe/bounswe2022group1/issues/578), [#579](https://github.com/bounswe/bounswe2022group1/issues/579), [#581](https://github.com/bounswe/bounswe2022group1/issues/581), [#637](https://github.com/bounswe/bounswe2022group1/issues/637)


#### a. Management Related Significant Issues:
* Frontend: Report of Group Meeting 28.11.2022 [#559](https://github.com/bounswe/bounswe2022group1/issues/559)
* Frontend: Extra meeting with Kadir on 05.12.2022 [#580](https://github.com/bounswe/bounswe2022group1/issues/580)
* Create outlines for Milestone 2 reports [#651](https://github.com/bounswe/bounswe2022group1/issues/651)


**Pull Requests:**
* Contents detail page - type: text (static) [PR #524](https://github.com/bounswe/bounswe2022group1/pull/524), [PR #529](https://github.com/bounswe/bounswe2022group1/pull/529)
* Frontend content (with back-end connection) [PR #588](https://github.com/bounswe/bounswe2022group1/pull/588)
* Reviewed: The merged version of frontend-kadir and frontend-content [PR#636](https://github.com/bounswe/bounswe2022group1/pull/636)



**Unit Tests:**
We haven't written any unit tests. 

</details>
<details>
<summary>Milestone 3</summary>

**Responsibilities:** 
* I was responsible for implementing the Resource detail page for Web.
* I was responsible for implementing the Discussion section on the resource page.
* I was responsible for implementing the Contributors section on the resource page.
* I was responsible for implementing the My notes functionality on the resource page.
* I was responsible for implementing the Edit resource page.
* I was responsible for implementing the upvote functionality.
* I was responsible for presenting the Web application to the customer.
* I was responsible for creating users, resources, discussion content, notes for the database.
* I was responsible for reviewing other team members' work.

**Main Contributions:** 
* I have implemented the Content (of a Learning space) page for Web. 
* I have implemented the Resource detail page for Web.
* I have implemented the Discussion section on the resource page.
* I have implemented the Contributors section on the resource page.
* I have implemented My notes functionality on the resource page.
* I have implemented the Edit resource page.
* I have implemented the upvote functionality.
* I have reviewed other team members' work.
* I have attended all group meetings and front-end team meetings.
* I performed the customer demo on 27.12.2022.
* I have written UI/UX and Scenarios sections for the Milestone 3 report.

#### a. Code Related Significant Issues:

* Frontend: Content page	[#589](https://github.com/bounswe/bounswe2022group1/issues/589)
* Frontend: New Aws Account	[#576](https://github.com/bounswe/bounswe2022group1/issues/576)
* Frontend: Resource page	[#813](https://github.com/bounswe/bounswe2022group1/issues/813)
* Frontend: Resource improvements on Discussion and Upvote functionality	[#814](https://github.com/bounswe/bounswe2022group1/issues/814)
* Frontend: Resource, upvote	[#815](https://github.com/bounswe/bounswe2022group1/issues/815)
* Frontend: Resource, Notes	[#816](https://github.com/bounswe/bounswe2022group1/issues/816)
* Frontend: Resource, edit page	[#817](https://github.com/bounswe/bounswe2022group1/issues/817)
* Frontend: Resource, note, bugfix	[#872](https://github.com/bounswe/bounswe2022group1/issues/872)
* Frontend: UI/UX and Scenario for Milestone 3	[#962](https://github.com/bounswe/bounswe2022group1/issues/962)










#### a. Management Related Significant Issues:
* Add data to the database for final presentation	[#818](https://github.com/bounswe/bounswe2022group1/issues/818)



**Pull Requests:**

* Frontend resourcev1 - logo fix	[PR#871](https://github.com/bounswe/bounswe2022group1/pull/871)
* personal notes is now only one single note	[PR#870](https://github.com/bounswe/bounswe2022group1/pull/870)
* empty url fields are replaced with non-empty string	[PR#854](https://github.com/bounswe/bounswe2022group1/pull/854)
* Frontend resourcev1 Edit resource & my notes	[PR#852](https://github.com/bounswe/bounswe2022group1/pull/852)
* Frontend resourcev1	[PR#832](https://github.com/bounswe/bounswe2022group1/pull/832)



**Unit Tests:**
We haven't written any unit tests. 
</details>


</details>
<details>
<summary>Kadir Gökhan SEZER</summary>

**Member:** Kadir Gökhan Sezer, Group 1, Frontend Team, Online Learning Project (OLP), [Personal Page](https://github.com/bounswe/bounswe2022group1/wiki/Kadir-Gokhan-Sezer)

**Responsibilities:** 

* I was responsible to attend all the meetings.
* I was responsible for creating the project and configuring the routine methods between pages.
* I was responsible for designing homepage page.
* I was responsible for reviewing my team member's work.
* I was responsible for distribution of the work to be done each member.
* I was responsible to help my team if they needed.
* I was responsible to follow what the rest of the team has done.
* I was responsible for writing frontend implementation of change password endpoint.
* I was responsible for writing frontend implementation of add learning space endpoint.
* I was responsible for writing frontend implementation of filter learning space endpoint.
* I was responsible for writing frontend implementation of list learning space endpoint.
* I was responsible for writing frontend implementation of sign-in endpoint.
* I was responsible for writing frontend implementation of sign-up endpoint.
* I was responsible for writing frontend implementation of profile endpoint.
* I was responsible for reviewing my team member's work.
* I was responsible for routing beetween the pages.
* I was responsible for the authentication layer.
* I was responsible for solving my team member's problems that they encounter NextJS.
* I was responsible for migration of our project from ReactJS to NextJS.
* I was responsible for writing frontend of login page.
* I was responsible for filling Frontend related things in Milestone 3
* I was responsible for detecting and fixing bugs on Frontend.
* I was responsible for distribution of the work to be done each member 
* I was responsible for writing frontend of register page.
* I was responsible for sync of Frontend with back-end and mobile
* I was respobislbe for writing frontend of change password page.
* I was responsible for writing frontend of profile page.
* I was responsible for deployment of the frontend.
* I was responsible for buying the domain.
* I was responsible for configuration of the domain.
* I was responsible for everything related to Homepage.
* I was responsible for listing all learning spaces in homepage.
* I was responsible for filtering learning spaces in homepage.
* I was responsible for adding learning space in homepage.
* I was responsible for everything related to Profile.
* I was responsible for adding profile page.
* I was responsible for adding profile photo.
* I was responsible for changing profile photo.
* I was responsible for changing password.
* I was responsible for adding/editing "About Me" section.
* I was responsible for everything related to Login.
* I was responsible for authentication layer.
* I was responsible for everything related to Forgot Password page.
* I was responsible for functionality of forgot password page.
* I was responsible for everything related to Register Page.
* I was responsible for everything related to Change Password Page.
* I was responsible for creating mock for the backend.
* I have introduced nextjs framework into out team.
* I have introduced new logo design into our team.




**Main Contributions:** 

* I have implemented home-page for Web.
* I struggled with understanding the login and sign up part. I fixed them.
* I made the api connections of the login,logout,register and sign up pages.
* I did research to show my teammates beautiful website designs.
* I compared website designs and chose the most suitable one with my group friends.
* I participated into the all group meetings both Frontend and overall team.
* I built the Reactjs project structure. I designed the folder structure. I adjusted the project accordingly.
* I also handled the token based system. 
* I reviewed my team member's work.
* I helped my friends with reactjs. I helped them when they had problems.
* I introduced Frontend,Android and Backend label to our repository.
* I created the profile page. When I log in, I set it to go to the profile page with that token. With that token, I set it to logout and go to the homepage again. I set the profile page checking for the existence of the token. Ece filled out the profile part.
* I made the necessary preparations for the deployment part. I worked it from this [site](https://jsramblings.com/dockerizing-a-react-app/). I asked my friends to fulfill their responsibilities. I waited for them to do it. If they won't, I told them to tell me that I would do the deployment part accordingly. There was no answer. I wrote the Dockerfile. @Ege did the deployment part. During this process, we had these problems because of my teammates not helping us.
* I have implemented what I was responsible for.
* I have attended all group meetings and front-end team meetings.
* I reviewed my team member's work.
* I have participated in designing the flow and routing of pages during meetings.
* I have participated in designing the visual outlines of the Learning Space and Contents pages.
* I have tried to help my team members when they encounter problems.



#### a. Code Related Significant Issues:

* Know-how about Docker: https://github.com/bounswe/bounswe2022group1/issues/307
* React Learning : https://github.com/bounswe/bounswe2022group1/issues/322
* Frontend: NPM: https://github.com/bounswe/bounswe2022group1/issues/473
* Frontend: ReactJS Folder Structure: https://github.com/bounswe/bounswe2022group1/issues/373
* Frontend: Usage of Mui: https://github.com/bounswe/bounswe2022group1/issues/374
* Frontend: Sync with the Huseyyin Seyyid: https://github.com/bounswe/bounswe2022group1/issues/375
* Frontend: What is API over ReactJS?: https://github.com/bounswe/bounswe2022group1/issues/376
* Frontend: Onclick funtion over href: https://github.com/bounswe/bounswe2022group1/issues/377
* Frontend: How to run react on other parts: https://github.com/bounswe/bounswe2022group1/issues/378
* Frontend: Create temporary logo: https://github.com/bounswe/bounswe2022group1/issues/379
* Frontend: Domain of the project: https://github.com/bounswe/bounswe2022group1/issues/380
* Frontend: What is CSS?: https://github.com/bounswe/bounswe2022group1/issues/381
* Frontend: Homepage template: https://github.com/bounswe/bounswe2022group1/issues/382
* Frontend: API iplementations of sign-up and sign-in pages: https://github.com/bounswe/bounswe2022group1/issues/383
* Frontend: for the v0.2, needs : https://github.com/bounswe/bounswe2022group1/issues/387
* Frontend: Group meeting: https://github.com/bounswe/bounswe2022group1/issues/389
* Frontend: Forgot password: https://github.com/bounswe/bounswe2022group1/issues/474
* Frontend: Content of the Homepage: https://github.com/bounswe/bounswe2022group1/issues/394
* Frontend: Profile Page: https://github.com/bounswe/bounswe2022group1/issues/430
* Frontend: Token on local storage: https://github.com/bounswe/bounswe2022group1/issues/433
* Frontend: Logout page: https://github.com/bounswe/bounswe2022group1/issues/435
* Frontend: with the help of @egetaga, Dockerfile: https://github.com/bounswe/bounswe2022group1/issues/464
* Frontend: Data structure of webpage: https://github.com/bounswe/bounswe2022group1/issues/468
* Frontend: Final version: https://github.com/bounswe/bounswe2022group1/issues/472
* Work on Mui [373](https://github.com/bounswe/bounswe2022group1/issues/374)
* Frontend: Deployment of our project  [#512](https://github.com/bounswe/bounswe2022group1/issues/512) 
* Frontend: NextJS [527](https://github.com/bounswe/bounswe2022group1/issues/527) 
* Frontend: Auth Layer  [528](https://github.com/bounswe/bounswe2022group1/issues/528)
* Backend: Logout Endpoint [531](https://github.com/bounswe/bounswe2022group1/issues/531)
* Frontend: Dockerizing and deploying an hello-world project [#511](https://github.com/bounswe/bounswe2022group1/issues/511) 
* Frontend: Homepage   [579](https://github.com/bounswe/bounswe2022group1/issues/579)
* Frontend: Profile Page  [578](https://github.com/bounswe/bounswe2022group1/issues/578) 
* Frontend: Change password [658](https://github.com/bounswe/bounswe2022group1/issues/658)
* Frontend: Auth Layer of the Project [581](https://github.com/bounswe/bounswe2022group1/issues/581) 
* Frontend: New Aws Account [576](https://github.com/bounswe/bounswe2022group1/issues/576) 
* Frontend: Deployment [638](https://github.com/bounswe/bounswe2022group1/issues/638) 
* Frontend: Create a Learning Space [659](https://github.com/bounswe/bounswe2022group1/issues/659)
* Frontend: NextJS Framework  [577](https://github.com/bounswe/bounswe2022group1/issues/577)
* Frontend: AWS Instance - Docker [#509](https://github.com/bounswe/bounswe2022group1/issues/509) 
* Frontend: Domain of the instance [#510](https://github.com/bounswe/bounswe2022group1/issues/510) 
* Frontend: Deployment of Frontend | [583](https://github.com/bounswe/bounswe2022group1/issues/583)
* Frontend: README [655](https://github.com/bounswe/bounswe2022group1/issues/655) 
* Frontend: Dockerfile[638](https://github.com/bounswe/bounswe2022group1/issues/638) 
* Frontend: Readme file fixed | [670](https://github.com/bounswe/bounswe2022group1/issues/670)
* Frontend: EC2 and Route53  [657](https://github.com/bounswe/bounswe2022group1/issues/657)
* Frontend: Filter button over the learning spaces [660](https://github.com/bounswe/bounswe2022group1/issues/660) 
* Frontend: Homepage [579](https://github.com/bounswe/bounswe2022group1/issues/579) 
* Frontend: Cards version [727](https://github.com/bounswe/bounswe2022group1/issues/727) 
* Frontend: Creating Learning Space [728](https://github.com/bounswe/bounswe2022group1/issues/728) 
* Backend: Photo of a Learning Space [729](https://github.com/bounswe/bounswe2022group1/issues/729) 
* Backend: Cors problem [730](https://github.com/bounswe/bounswe2022group1/issues/730) 
* Frontend: Meeting with @ecesrkn [748](https://github.com/bounswe/bounswe2022group1/issues/748)
* Frontend: Annotations  [749](https://github.com/bounswe/bounswe2022group1/issues/749)
* Frontend: Homepage and Resource Page are Merged  [750](https://github.com/bounswe/bounswe2022group1/issues/750)
* Frontend: Solving @ecesrkn problems [Commit](https://github.com/bounswe/bounswe2022group1/commit/f45b76ef4904a187162095176383de7bbd76927f)
* Frontend: Home Button [822](https://github.com/bounswe/bounswe2022group1/issues/822) 
* Frontend: New Version of the Homepage [827](https://github.com/bounswe/bounswe2022group1/issues/827)
* Frontend: Forgot Password [819](https://github.com/bounswe/bounswe2022group1/issues/819) 
* Frontend: Font is changed [824](https://github.com/bounswe/bounswe2022group1/issues/824)
* Frontend: New Profile Page[825](https://github.com/bounswe/bounswe2022group1/issues/825)
* Frontend: For Deployment [830](https://github.com/bounswe/bounswe2022group1/issues/830) 
* Backend: Cors problem  [730](https://github.com/bounswe/bounswe2022group1/issues/730) 
* Frontend: Create a Learning Space Page [828](https://github.com/bounswe/bounswe2022group1/issues/828) 
* Backend dev test bugfix [856]( https://github.com/bounswe/bounswe2022group1/pull/856) 
* Frontend-Kadir -> Frontend: Homepage, Profile  [857]( https://github.com/bounswe/bounswe2022group1/pull/857) 
* Unittests: content edit, fav, unfav user from id [858]( https://github.com/bounswe/bounswe2022group1/pull/858) 
* Frontend-kadir -> Frontend [867]( https://github.com/bounswe/bounswe2022group1/pull/867) 
* Frontend: Mock Data [896](https://github.com/bounswe/bounswe2022group1/issues/896) 
* Frontend: DockerHub [897](https://github.com/bounswe/bounswe2022group1/issues/897)
* Frontend: CI&CD [898](https://github.com/bounswe/bounswe2022group1/issues/898) 
* Frontend -> Master  [899]( https://github.com/bounswe/bounswe2022group1/pull/899) 
* Frontend: Profile Page [900](https://github.com/bounswe/bounswe2022group1/issues/900) 
* Frontend: Forgot Password [902](https://github.com/bounswe/bounswe2022group1/issues/902) 
* Frontend: Mock Data [906](https://github.com/bounswe/bounswe2022group1/issues/906) 
* Frontend: Last Sync [940](https://github.com/bounswe/bounswe2022group1/issues/940) 
* Frontend: Mock Data [936](https://github.com/bounswe/bounswe2022group1/issues/936) 
* Frontend: Deployment of the final version  [945](https://github.com/bounswe/bounswe2022group1/issues/945)






#### a. Management Related Significant Issues:

* Group work distribution: https://github.com/bounswe/bounswe2022group1/issues/281
* Adding Labels: https://github.com/bounswe/bounswe2022group1/issues/321
* Checking group members: https://github.com/bounswe/bounswe2022group1/issues/282
* Reviewing GDPR Rules: https://github.com/bounswe/bounswe2022group1/issues/294
* Reviewing KVKK Rules: https://github.com/bounswe/bounswe2022group1/issues/295
* Correcting the ambiguity on the issue: https://github.com/bounswe/bounswe2022group1/issues/296
* Reviewing Contribution Plan: https://github.com/bounswe/bounswe2022group1/issues/301
* Reviewing Homepage: https://github.com/bounswe/bounswe2022group1/issues/303
* Outcomes of the meeting on 11.10.2022: https://github.com/bounswe/bounswe2022group1/issues/308
* Frontend Team Meeting: https://github.com/bounswe/bounswe2022group1/issues/318
* We need labels like Frontend,Backend, etc.:https://github.com/bounswe/bounswe2022group1/issues/321
* Group mail: https://github.com/bounswe/bounswe2022group1/issues/324
* Issue Template V2: https://github.com/bounswe/bounswe2022group1/issues/330
* Meeting with the team: https://github.com/bounswe/bounswe2022group1/issues/374
* Review of requirements: https://github.com/bounswe/bounswe2022group1/issues/470
* User requirements is reviewed. : https://github.com/bounswe/bounswe2022group1/issues/479
* Glossary and Requirements for Practice.app is reviewed.: https://github.com/bounswe/bounswe2022group1/issues/471
* An update on Requirements 1.2.2.1 Profile Specifications  [637](https://github.com/bounswe/bounswe2022group1/issues/637) 
* Frontend: Progress of my task [582](https://github.com/bounswe/bounswe2022group1/issues/582)
* Frontend: Extra Meeting with @ecesrkn [580](https://github.com/bounswe/bounswe2022group1/issues/580) 
* Frontend: Report of Group Meeting 28.11.2022  [559](https://github.com/bounswe/bounswe2022group1/issues/559)
* Frontend: Extra group meeting with @ecesrkn [661](https://github.com/bounswe/bounswe2022group1/issues/661)
* Backend: Cors problem [730](https://github.com/bounswe/bounswe2022group1/issues/730) 
* Frontend: Meeting with @ecesrkn [748](https://github.com/bounswe/bounswe2022group1/issues/748)
* Frontend: Solving @ecesrkn problems [Commit](https://github.com/bounswe/bounswe2022group1/commit/f45b76ef4904a187162095176383de7bbd76927f)
* Frontend: For Deployment [830](https://github.com/bounswe/bounswe2022group1/issues/830) 
* Frontend: Sync of the team [820](https://github.com/bounswe/bounswe2022group1/issues/820)
* Frontend: AWS Account  [821](https://github.com/bounswe/bounswe2022group1/issues/821) 
* Backend: Cors problem  [730](https://github.com/bounswe/bounswe2022group1/issues/730) 
* Frontend: Sync with the Mobile team[823](https://github.com/bounswe/bounswe2022group1/issues/823) 
* Frontend: Last Meeting [855](https://github.com/bounswe/bounswe2022group1/issues/855) 




**Pull Requests:**
* Changes according to the new term [#302](https://github.com/bounswe/bounswe2022group1/pull/302)
* addition of newcomers [#305](https://github.com/bounswe/bounswe2022group1/pull/305)
* I created the frontend-v0.2 branch. The whole project is based on that brach. All of the team worked on that. 
* 0.1.0-alpha #475: https://github.com/bounswe/bounswe2022group1/pull/475
* The merged version of frontend-kadir and frontend-content [636](https://github.com/bounswe/bounswe2022group1/pull/636)
* Docker file updated [654](https://github.com/bounswe/bounswe2022group1/pull/654)
* Create frontend_project_plan.md [465](https://github.com/bounswe/bounswe2022group1/pull/465)
* Frontend content [588](https://github.com/bounswe/bounswe2022group1/pull/588)
* Commands of the nextjs is added [656](https://github.com/bounswe/bounswe2022group1/pull/656)
* Instructions of frontend is added to Readmen [667](https://github.com/bounswe/bounswe2022group1/pull/667)
* (Review) empty url fields are replaced with non-empty string  [852]( https://github.com/bounswe/bounswe2022group1/pull/852) 
* (Review) Home Page Favorite Learning Spaces ( https://github.com/bounswe/bounswe2022group1/pull/848) 
* (Review) Instructions of Frontend App Dependencies Updated [889](https://github.com/bounswe/bounswe2022group1/pull/889) 
* (Review) Backend dev test bugfix [856]( https://github.com/bounswe/bounswe2022group1/pull/856) 
* Frontend-Kadir -> Frontend: Homepage, Profile  [857]( https://github.com/bounswe/bounswe2022group1/pull/857) 
* (Review) Unittests: content edit, fav, unfav user from id [858]( https://github.com/bounswe/bounswe2022group1/pull/858) 
* Frontend-kadir -> Frontend  [866]( https://github.com/bounswe/bounswe2022group1/pull/866) 
* Frontend-Kadir -> Frontend: Homepage, Profile  [867]( https://github.com/bounswe/bounswe2022group1/pull/867) 
* Frontend-kadir -> Frontend [867]( https://github.com/bounswe/bounswe2022group1/pull/867) 
* (Rewview) Currently, a user can see all notes, but a user can only see his/her own note. I fixed this bug [869]( https://github.com/bounswe/bounswe2022group1/pull/869) 
* Frontend -> Master  [899]( https://github.com/bounswe/bounswe2022group1/pull/899)



**Unit Tests:**
Since frontend testing is done via human computer interaction, I haven't coded any unit test. 

**Additional Information:**
I actually noted what I have done in this [link](https://github.com/bounswe/bounswe2022group1/wiki/Kadir-Gokhan-Sezer). This link can also be used to track my work.
</details>


<details>
<summary>Ege Onur TAĞA</summary>

**Member:** Ege Onur Tağa, Group1, Backend, Online Learning Project (OLP) - Budemi, [Personal Page](https://github.com/bounswe/bounswe2022group1/wiki/Ege-Onur-Taga)

**Responsibilities for Milestone 3:** 
* I was responsible for bug fixing in the profile page (when user enrolled and then disenrolled, our backend still showed her as enrolled). 
* I was responsible for implementing a functionality to favorite and unfavorite learning spaces (app/favorite and app/unfavorite). 
* I was responsible for bug fixing the favorites functionality (a user could favorite the same learning space multiple times).
* I was responsible for implementing annotation support in the backend (separate project running on a different endpoint). 
* On top of that, I was responsible for creating a project and deploying it into AWS EC2 for annotation support.
* I was responsible for fixing the bug in the patch method of profile page. 
* I was responsible for meeting with my team members to discuss the customer milestone 3. 
* I was responsible for reviewing my team member's pull requests and issues. 
* I was responsible for implementing editing content. 
* I was responsible for bug fixing the unit tests (discussion and leave learning space failed due to the changing data model.). 
* I was responsible for writing unit tests for all my endpoints in the customer milestone 3 (I have written the unit tests for milestone 1 and 2 already, and wrote the ones for content edit, fav, unfav user from id, and tests for get, post, patch, delete for annotation).  
* I was responsible for integrating our final backend software to master. 
* I was responsible for preparing API endpoint docs for the endpoints I have written. 

 
**Main Contributions for Milestone 3:** The backend team at Budemi (consisting of me and Kadir Kalkan) worked really well together and were super organized. We were able to create a bunch of endpoints that made things easier for the frontend and mobile teams, and it was all because we had such a strong team dynamic. We all helped each other out and learned from each other throughout the project. My specific responsibilities included implementing and bugfixing the codebase, annotations, and deployment. I've listed my contributions below for you to check out.

* I bug fixed the profile page (when user enrolled and then disenrolled, our backend still showed her as enrolled). 
* I implemented a functionality to favorite and unfavorite learning spaces (app/favorite and app/unfavorite). 
* I implemented annotation support in the backend (separate project running on a different endpoint). 
* I fixed the bug in the patch method of profile page. 
* I met with my team members to discuss the customer milestone 3.
* I reviewed my team member's pull requests and issues.
* I implemented functionality to editing content. 
* I reviewed my team member's pull requests and issues. 
* I bug fixed the unit tests (discussion and leave learning space failed due to the changing data model.). 
* I did an introductory speech in the customer milestone. 
* I wrote unit tests for all my endpoints in the customer milestone 2 (I had written the unit tests for milestone 1 and 2 already, and and wrote the ones for content edit, fav, unfav user from id, and tests for get, post, patch, delete for annotation).  
* I prepared API endpoints for the endpoints I have written. 
* I was responsible for integrating our final backend software to master. 
* I wrote the executive summary, software package and standards sections in the milestone 3 group review. 

#### a. Code Related Significant Issues for Milestone 3:
* [Backend - Bug Fix in the Profile Page](https://github.com/bounswe/bounswe2022group1/issues/757)
* [Backend - Favorites bug ](https://github.com/bounswe/bounswe2022group1/issues/836)
* [Backend - Implementing annotations API  ](https://github.com/bounswe/bounswe2022group1/issues/839)
* [Backend - Creating a project and deploying it into AWS EC2 instance for the annotations ](https://github.com/bounswe/bounswe2022group1/issues/840)
* [Backend - Bugfix in the profile page ](https://github.com/bounswe/bounswe2022group1/issues/851)



#### a. Management Related Significant Issues for Milestone 3:
* [Meeting for the final customer presentations ](https://github.com/bounswe/bounswe2022group1/issues/868)
* [Milestone 3: Writing Executive Summary ](https://github.com/bounswe/bounswe2022group1/issues/949)
* [Milestone 3: Writing Standards Section ](https://github.com/bounswe/bounswe2022group1/issues/950)
* [Milestone 3: Writing Software Package Section ](https://github.com/bounswe/bounswe2022group1/issues/951)




**Pull Requests for Milestone 3:**
* [ Implemented user_id to user retrieve functionality ](https://github.com/bounswe/bounswe2022group1/pull/756)
* [Backend dev favorite learning spaces ](https://github.com/bounswe/bounswe2022group1/pull/760)
* [Implemented editing content  ](https://github.com/bounswe/bounswe2022group1/pull/761)
* [I implemented annotations support on the backend.  ](https://github.com/bounswe/bounswe2022group1/pull/788)
* [Bugfixed the multiple favorites problem ](https://github.com/bounswe/bounswe2022group1/pull/837)
* [Fixed the bug in the patch methd of profileApiView ](https://github.com/bounswe/bounswe2022group1/pull/853)
* [Backend dev test bugfix ](https://github.com/bounswe/bounswe2022group1/pull/856)
* [Unittests: content edit, fav, unfav user from id ](https://github.com/bounswe/bounswe2022group1/pull/858)
* [Tests for get, post, patch, delete for annotation ](https://github.com/bounswe/bounswe2022group1/pull/861)
* [Backend-Final Customer Milestone update ](https://github.com/bounswe/bounswe2022group1/pull/923)



**Unit Tests for Milestone 3:**
  
From first milestone until the second milestone:

* I have prepared unit tests for  content.
* I have prepared unit tests for edit content.
* I have prepared unit tests for favoriting a learning space.
* I have prepared unit tests for unfavoriting a learning space.
* I have prepared unit tests for user from id.
* I have prepared unit tests for Annotation API including get, post, patch, delete for annotation. 
* You may check their codes in this [PR](https://github.com/bounswe/bounswe2022group1/pull/858) and for the Annotation: [PR](https://github.com/bounswe/bounswe2022group1/pull/861). 

As part of my development process, I made sure to write unit tests for all of the code that I created. This was an important step to ensure that the code was working properly and met the desired specifications. By writing these unit tests, I was able to catch any errors or issues before the code was deployed, leading to a smoother and more efficient development process.


**Additional Information for Milestone 3:** I assisted the frontend and android teams by providing online support to help them utilize our APIs. Despite having comprehensive documentation, there were times when they required further explanation and clarification on certain points. To ensure that they were able to use our APIs effectively, I made myself available to answer their questions and provide guidance as needed.



**Responsibilities for Milestone 2:** 
* I was responsible for implementing the discussion related endpoints (/app/discussion/ and /app/discussion-list/). 
* I was responsible for implementing listing endpoint (app/learning-space-list/).
* I was responsible for implementing searching related endpoints (app/learning-space-search/ and app/learning-space-tag-search/). 
* On top of that, I was responsible for creating data models for these endpoints in Django.
* I was responsible for adding tagging specification to learning spaces. 
* I was responsible for dockerizing the backend application. 
* I was responsible for deploying the backend application into AWS EC2 instance. 
* I was responsible for reviewing my team member's pull requests and issues. 
* I was responsible for preparing slides for the customer milestone 2. 
* I was responsible for doing an introductory speech in the customer milestone. 
* I was responsible for writing unit tests for all my endpoints in the customer milestone 2 (I have written the unit tests for milestone 1 already).  
* I was responsible for fixing bugs in the backend software. 
* I was responsible for reviewing my team member's work in their pull requests and issues. 
* I was responsible for preparing API endpoints for the endpoints I have written. 

 
**Main Contributions for Milestone 2:** As a backend team of Budemi, we were very organized and had a strong team mentality. I see that we provided many (17) endpoints that facilitate the jobs of frontend and mobile and it is only possible because of our strong team mentality. During the all parts of the project, we learned from each other. As a team member, apart from implementing my parts, which are summarized here, we also reached and learned from each other. I was responsible for implementing the codebase and also deployment. I summarized my contributions below for your review. 

* I implemented the discussion related endpoints (/app/discussion/ and /app/discussion-list/). 
* I implemented listing endpoint (app/learning-space-list/).
* I implemented searching related endpoints (app/learning-space-search/ and app/learning-space-tag-search/). 
* I created data models for these endpoints in Django.
* I added tagging specification to learning spaces. 
* I dockerized the backend application. 
* I deployed the backend application into AWS EC2 instance. 
* I reviewed my team member's pull requests and issues. 
* I prepared slides for the customer milestone 2. 
* I did an introductory speech in the customer milestone. 
* I wrote unit tests for all my endpoints in the customer milestone 2 (I have written the unit tests for milestone 1 already).  
* I reviewed my team member's contributions in their pull requests and issues. 
* I prepared API endpoints for the endpoints I have written. 
* I explained the use of our endpoints to Android team and also reviewed their implementation. 
* I wrote the executive summary and standards sections in the milestone 2 group review. 

#### a. Code Related Significant Issues for Milestone 2:
* [Backend - Implementing the Discussion API ](https://github.com/bounswe/bounswe2022group1/issues/548)
* [Backend - Implementing Searching and Listing for Learning Spaces ](https://github.com/bounswe/bounswe2022group1/issues/552)
* [Backend- bugfix and adding tag functionality ](https://github.com/bounswe/bounswe2022group1/issues/556)
* [Backend - Implementing Tag Search API ](https://github.com/bounswe/bounswe2022group1/issues/560)
* [Backend - Writing an API doc for my APIs ](https://github.com/bounswe/bounswe2022group1/issues/561)
* [Backend - Deployment into AWS ](https://github.com/bounswe/bounswe2022group1/issues/561)



#### a. Management Related Significant Issues for Milestone 2:
* [Meeting with Android Team ](https://github.com/bounswe/bounswe2022group1/issues/613)
* [Milestone 2: Writing Executive Summary ](https://github.com/bounswe/bounswe2022group1/issues/666)
* [Milestone 2: Writing Standards Section ](https://github.com/bounswe/bounswe2022group1/issues/668)


**Pull Requests for Milestone 2:**
* [Backend dev discussion ](https://github.com/bounswe/bounswe2022group1/pull/547)
* [Revert "Backend dev discussion" ](https://github.com/bounswe/bounswe2022group1/pull/549)
* [Backend dev discussion forum ](https://github.com/bounswe/bounswe2022group1/pull/550)
* [Implemented an APIs searching and listing all Learning Spaces ](https://github.com/bounswe/bounswe2022group1/pull/551)
* [Implemented tagging, fixed bug,improved LSpace API ](https://github.com/bounswe/bounswe2022group1/pull/555)
* [Implemented tag search functionality ](https://github.com/bounswe/bounswe2022group1/pull/557)
* [I have prepared tests for discussion and search ](https://github.com/bounswe/bounswe2022group1/pull/635)
* [Backend Second Milestone Codebase ](https://github.com/bounswe/bounswe2022group1/pull/640)



**Unit Tests for Milestone 2:**
  
* I have prepared unit tests for discussion.
* I have prepared unit tests for discussion list.
* I have prepared unit tests for learning space list.
* I have prepared unit tests for search with parameter.
* I have prepared unit tests for search with tag.
* You may check their codes in this [PR](https://github.com/bounswe/bounswe2022group1/pull/635)


In the end, I have written unit tests for all the code I have developed. 

**Additional Information for Milestone 2:** I have carried out online support to both the frontend and android teams in using our APIs. We have fully documented, yet they sometimes still needed further explanation.

**Responsibilities for Milestone 1:** I was responsible for the dockerization and deployment for the OLP. Moreover, I have implemented login, logout, change-password functionalities, together with writing test cases for register, login and logout. Also, I was responsible for editing glossary and requirement pages. Additonally, I was responsible for  presentation slides and also preparing the scenarios for the customer meeting. 

**Main Contributions for Milestone 1:** I have implemented login, logout and change password functionalities. Moreover, I dockerized the backend project and deployed into AWS EC2 instance. Additionally I prepared a presentation and a scenario for the customer meeting. Another important thing I did is to edit the glossary and requirements for the project. Moreover, I reviewed and edited the semantic searching page. 

#### a. Code Related Significant Issues for Milestone 1:
* Dockerization and Deployment into AWS EC2: https://github.com/bounswe/bounswe2022group1/issues/342
* Implementing login, logout and change-password functionalities: https://github.com/bounswe/bounswe2022group1/issues/368
* Implementing unit tests for register, login and logout: https://github.com/bounswe/bounswe2022group1/issues/369
* Learning Django: https://github.com/bounswe/bounswe2022group1/issues/320

#### a. Management Related Significant Issues for Milestone 1: 
* Checking and updating Glossary and Requirements: https://github.com/bounswe/bounswe2022group1/issues/297
* Reviewing Semantic Search Page: https://github.com/bounswe/bounswe2022group1/issues/298
* Preparing a presentation and scenarios for Milestone 1 Customer Meeting: https://github.com/bounswe/bounswe2022group1/issues/405
* Editing authentication related requirements slightly: https://github.com/bounswe/bounswe2022group1/issues/437

**Pull Requests for Milestone 1:** 
* Backend-dev Login, logout and change password functionalities: https://github.com/bounswe/bounswe2022group1/pull/364
* Added test cases for login, logout and register: https://github.com/bounswe/bounswe2022group1/pull/367
* Adding the latest Docker files for AWS EC2 deployment: https://github.com/bounswe/bounswe2022group1/pull/426
* Merging Backend-Development into master https://github.com/bounswe/bounswe2022group1/pull/431
* Adding communicator in parentheses next to me: https://github.com/bounswe/bounswe2022group1/pull/300

**Unit Tests for Milestone 1:** 

* I have prepared unit tests for register
* I have prepared unit tests for login
* I have prepared unit tests for logout
* You may check their codes in this [PR](https://github.com/bounswe/bounswe2022group1/pull/367)

**Additional Information for Milestone 1:**
I have carried out online support to both the frontend and android teams in using our APIs. We have fully documented, yet they sometimes still needed further explanation. 

</details>

<details>
<summary>Ahmet Cemil YAZICI</summary>

**Member:** Ahmet Cemil YAZICI, Group 1, Android Team, Online Learning Project(Budemi), [Personal Page](https://github.com/bounswe/bounswe2022group1/wiki/Ahmet-Yazici)

**Responsibilities for Milestone 1:** 
I have dealt with Scenario & Mockups creating the Scenario and Mockup slides with my teammate Ömer Özdemir, Harun Erkurt. I have also designed the homepage of the app, I have designed the main page, changed the visibility of the buttons according to user token which is responsible for checking if the user is logged or guest. I also took part in the reviewing process for some of my teammates’ pull requests and issues.

**Responsibilities for Milestone 2:** 

* I was responsible for work distribution decisions for Android team.
* I took on the main page design and implementation.
* I was responsible for profile page design and implementation.
* I have also designed the see profile page design and endpoint connection.
* I was responsible for edit profile page design and endpoint connection.
* I was resposible for Mockup & Scenarios for this term.
* I have changed the requirements according to changes on the project as we go on with the project.
* I have reviewed and changed necessary UML sequence diagrams.
* I was responsible for documenting the changes on requirements for milestone 2.
* I was responsible for setting the APK icon on android team.

**Responsibilities for Milestone 3:** 

* I was responsible for work distribution decisions for Android team.
* I took on the main page design and implementation.
* I was responsible for profile page design and implementation.
* I have also designed the see profile page design and endpoint connection.
* I was responsible for edit profile page design and endpoint connection.
* I was resposible for Mockup & Scenarios for this term.
* I have changed the requirements according to changes on the project as we go on with the project.
* I have reviewed and changed necessary UML sequence diagrams.
* I was responsible for documenting the changes on requirements for milestone 3.
* I was responsible for changing the APK icon on android team.
* I was responsible for adding navigation bar to change password page.
* I was responsible for adding navigation bar to profile page.
* I was responsible for adding new resources for presentation (20 of them).
* I was in charge of code reviews for this milestone, approving pull requests etc...
* I did background, text colouring for some pages.

**Main Contributions for Milestone 1:** 
I have implemented the xml and activity file of main page, found example png files on google and put on drawables. Used images for example main page and image buttons. I have also checked if user is logged or not and set visibility accordingly. I have reviewed and merged several files, made several pull requests for my own changes. I also bugfixed my friends code, solved the unexpected errors.

**Main Contributions for Milestone 2:** 
I took on being a part of Android team on the first meeting, I have played an active role on duty assignments throughout the project. I have started with the main page implementation and design, i have put on the necessary buttons and images. I have then worked on profile page which we access through main page. I have implemented and designed see profile page and edit profile change. I then worked on endpoint and database connection for these pages. I set the APK icon on Android APP. In the end i took notes on the milestone presentation for further improvements. I have wrote the requirement changes progress for this milestone 2.

**Main Contributions for Milestone 3:** 
I have played an active role on duty assignments throughout the project. I have started with the main page implementation and design, i have changed or improved the necessary buttons or images. I have then worked on profile page and fixed some bugs which we access through main page. I have implemented new features and designed see profile page and edit profile change. I then worked on endpoint and database connection for these pages. I set the new APK icon on Android APP. I have wrote the requirement changes progress for this milestone 3 group report.

#### a. Code Related Significant Issues for Milestone 1:

* [Collaborative Work on Android Studio](https://github.com/bounswe/bounswe2022group1/issues/346)
* [Initial Homepage Commits](https://github.com/bounswe/bounswe2022group1/issues/349)
* [View Binding Decision](https://github.com/bounswe/bounswe2022group1/issues/358)
* [Buttons for Homepage](https://github.com/bounswe/bounswe2022group1/issues/366)
* [Visibility Change on Guest](https://github.com/bounswe/bounswe2022group1/issues/417)

#### b. Management Related Significant Issues for Milestone 1:

* [Sequence Diagram Revisions](https://github.com/bounswe/bounswe2022group1/issues/309)
* [Android Team Meeting](https://github.com/bounswe/bounswe2022group1/issues/357)
* [Modifying Requirements](https://github.com/bounswe/bounswe2022group1/issues/421)
* [Creating Individual Report Template for Milestone 1](https://github.com/bounswe/bounswe2022group1/issues/424)
* [Scenario & Mockups](https://github.com/bounswe/bounswe2022group1/issues/438)

#### a. Code Related Significant Issues for Milestone 2:

* [profile page creation, functionality - Android #553](https://github.com/bounswe/bounswe2022group1/issues/553)
* [Adding profile creation page for new users. #575](https://github.com/bounswe/bounswe2022group1/issues/575)
* [Create - Edit Profile Page - Android #594](https://github.com/bounswe/bounswe2022group1/issues/594)
* [Android Team - Milestone 2 Coding Part Finished #600](https://github.com/bounswe/bounswe2022group1/issues/600)
* [Profile Page - Image POST API / Android #604](https://github.com/bounswe/bounswe2022group1/issues/604)
* [APK Icon Set - Android #630](https://github.com/bounswe/bounswe2022group1/issues/630)

#### b. Management Related Significant Issues for Milestone 2:

* [Customer Meeting Evaluation - Android Team #503](https://github.com/bounswe/bounswe2022group1/issues/503)
* [Android Team Meeting #515](https://github.com/bounswe/bounswe2022group1/issues/515)
* [Updating requirements to match current project plan - Android #585](https://github.com/bounswe/bounswe2022group1/issues/585)
* [Profile Page Endpoints Change Proposal - Android #573](https://github.com/bounswe/bounswe2022group1/issues/572)
* [Milestone 2 Tag #586](https://github.com/bounswe/bounswe2022group1/issues/586)
* [Work Distribution - Android #587](https://github.com/bounswe/bounswe2022group1/issues/587)
* [Requirement changes progress #647](https://github.com/bounswe/bounswe2022group1/issues/647)

#### a. Code Related Significant Issues for Milestone 3:

* [Implementation and Editing Action Bar #707](https://github.com/bounswe/bounswe2022group1/issues/707)
* [App Icon Changed - Android #877](https://github.com/bounswe/bounswe2022group1/issues/877)
* [Added navigation bar to Change Password - Android #892](https://github.com/bounswe/bounswe2022group1/issues/892)
* [Added navigation bar to Create Profile #893](https://github.com/bounswe/bounswe2022group1/issues/893)
* [Bugfix - Android #918](https://github.com/bounswe/bounswe2022group1/issues/918)

#### b. Management Related Significant Issues for Milestone 3:

* [Navigation Bar on All Pages - Android #769](https://github.com/bounswe/bounswe2022group1/issues/769)
* [Changing Budemi APK icon - Android #796](https://github.com/bounswe/bounswe2022group1/issues/796)
* [Need to Add Navigation to Other Pages - Android #891](https://github.com/bounswe/bounswe2022group1/issues/891)
* [Mock Data and Rehearsal for Milestone 3 - Android #920](https://github.com/bounswe/bounswe2022group1/issues/920)
* [Adding resources for learning space Python #931](https://github.com/bounswe/bounswe2022group1/issues/931)

**Pull Requests for Milestone 1:** 

* [First Pull for Homepage](https://github.com/bounswe/bounswe2022group1/pull/348)
* [Buttons added on Homepage](https://github.com/bounswe/bounswe2022group1/pull/365)
* [Finalized Budemi Android Team](https://github.com/bounswe/bounswe2022group1/pull/418)
* [Creating a Fresh Branch for Working Code](https://github.com/bounswe/bounswe2022group1/pull/429)
* [Deleting Android from Master Because of an Error](https://github.com/bounswe/bounswe2022group1/pull/432)

**Pull Requests for Milestone 2:**

* [profile Changes - Android #545](https://github.com/bounswe/bounswe2022group1/pull/545)
* [Android dev ahmet, profile page changes #599](https://github.com/bounswe/bounswe2022group1/pull/599)

**Pull Requests for Milestone 3:**

* [Android main #884](https://github.com/bounswe/bounswe2022group1/pull/884)
* [navigation bar added to change password #888](https://github.com/bounswe/bounswe2022group1/pull/888)
* [navigation bar added to create profile #894](https://github.com/bounswe/bounswe2022group1/pull/894)
* [deleted android w/ omer #911](https://github.com/bounswe/bounswe2022group1/pull/911)
* [Android main #886](https://github.com/bounswe/bounswe2022group1/pull/886)

**Unit Tests for Milestone 1:**

* We have no unit tests implemented on android team due to backend team already implementing them for api's and android team used human interactions to test possible edges.

**Unit Tests for Milestone 2:**

* We have no unit tests implemented on android team due to backend team already implementing them for api's and android team used human interactions to test possible edges.

**Unit Tests for Milestone 3:**
* We have no unit tests implemented on android team due to backend team already implementing them for api's and android team used human interactions to test possible edges.

**Additional Information for Milestone 1:**
I have assumed several roles on top of my own to implement and bugfix several pages of my friends. Also helped to improve the designs, and codes. Checked other developer teams apps to get ideas and use on our project.

**Additional Information for Milestone 2:** 
I have took on additional responsibilities throughout the project for work distribution and 1v1's with professor. Peer learning with my group mates.

**Additional Information for Milestone 3:** 
I have took on additional responsibilities throughout the project for work distribution and 1v1's with professor. Peer learning with my group mates.

</details>