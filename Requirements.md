# 1.0 Introduction
Co-Learn is a platform for people who get a thrill from learning and love to share a knowledge. The purpose of this application is to create an environment for learning for the sake of learning.
# 2.0 Glossary
* Unsigned User : A user that has not been authenticated.
* Existing User : A user that has been authenticated.
* Learning Space : A page that displays content and tools to learn and teach about a specific subject relevant to that learning space.
* Topics : A forum post or a quiz that can be created inside a learning space.
* Learning Feed : A feed that displays the recent activity in the learning spaces that the user has subscribed to.
* Explore Page : A page that lists learning spaces in a sorted manner depending on the interests of the user-defined in their profile.
* Navigation Bar : A bar located on top of the web application that includes a search bar, a shortcut to explore the page, a shortcut to learning spaces, and a user menu.
* Search Bar: An input bar that accepts keywords to perform searches for learning spaces and topics.
* User Menu : A dropdown list that allows redirection to content such as the user profile, chats, settings, help page and a log out button.
* User Profile : A page that contains information about the user. 
* Chats: A private discussion between users that occurs on a separate page.
# 3.0 Functional Requirements
## 3.1 Sign Up, Sign In
* An unsigned user shall be able to browse learning spaces. 
* An unsigned user shall be able to register an account by providing a valid e-mail and a password. 
* An existing user shall be able to log in to their account using their defined e-mail and password.
* An existing user shall be able to reset their password following directions in the login page.
## 3.2 Search
* A signed in user shall be able to search for learning spaces by typing in keywords to the search bar. 
* A signed in user shall be able to search for topics by typing in keywords to the search bar. 
* When a signed in user performs a search, the search results shall be displayed in a new window.
## 3.3 Learning Feed
* A signed in user shall be able to view their learning feed in the home page. 
* The learning feed shall display recent topics based on the users subscribed learning spaces.
## 3.4 Explore Page
* The explore page shall display learning spaces based on the users interests defined in their profile.
## 3.5 Navigation Bar
* A signed in user shall be able to view their subscribed learning spaces by clicking the ‘My Learning Spaces’ button. 
* A signed in user shall be able to view learning spaces matching their interests by clicking the ‘Explore’ button.  
* A signed in user shall be returned to the home page after clicking on ‘Co-Learn’ icon.
## 3.6 User Menu
* A signed in user shall be able to browse the user menu by clicking the three lines on the top right corner. 
* The user menu shall display a button to navigate to the user profile.
* The user menu shall display a button to navigate to the chats of the user.
* The user menu shall display a button to navigate to the settings of the user.
* The user menu shall display a button to navigate to the help page.
* The user menu shall display a button to log out.
## 3.7 Learning Spaces
* A learning space shall display an overview of the learning space.  
* A learning space shall display a button to subscribe/unsubscribe to a learning space near its title. 
* A learning space shall display a prerequisites list, demonstrating the learning requirements for the learning space. 
* A learning space shall display a list of topics created inside the learning space in a sorted order by date. 
* A learning space shall display a button to create a topic. 
* A learning space shall display a list of active users that are currently visiting the learning space. 
* A learning space shall display a button near the active users to start a chat.
* A learning space shall display a list of related learning spaces, which are determined by the keywords used during the creation of learning spaces.
## 3.8 Topics
* When creating a topic, a user shall be able to choose between creating a forum post and creating a topic. 
* A forum post shall display input for a title during creation. 
* A forum post shall display input for content during creation.  
* A forum post shall display an attachment button for multimedia content during creation. 
* A forum post shall display a button to submit a forum post during creation. 
* A forum post shall display an error if the title and content are left empty when clicking the submit button. 
* The user should be able to upvote or downvote a post.
* The user should be able to upvote or downvote a comment in the post.
* The user should be able to reward other users who contribute to his/hers post with badges by clicking the menu button on their comments.
* A quiz shall display an input for a title during creation. 
* A quiz shall display an input for the question title during creation. 
* A quiz shall display an attachment button to attach multimedia during creation. 
* A quiz shall display minimum of two inputs for answers during creation. 
* A quiz shall display a button to add answers during creation. 
* A quiz shall display a button to add questions during creation. 
* A quiz shall display a button to publish quiz during creation. 
* When a publish quiz button is clicked, if there are no two answers for every question, the application shall display an error. 
* When a publish quiz button is clicked, if there are no titles for every question, the application shall display an error.
## 3.9 Chats
* A signed in user shall be able to view incoming messages from the correspondent user in real time.
* A signed in user shall be able to type an input and send a message to the correspondent user in real time by clicking the send button. 
## 3.10 User Profiles
* A signed in user shall be able to view their profile.
* A signed in user shall be able to view others' profile.
* A user profile shall display the username of the user.
* A user profile shall display the name of the user if provided by the user.
* A user profile shall display the surname of the user if provided by the user.
* A user profile shall display the background of the user if provided by the user.
* A user profile shall display the interests of the user if provided by the user.
* A user profile shall display a quick biography of the user if provided by the user.
* A signed in user shall be able to edit their profile by clicking the 'Edit Profile' button located in their own profile.
* A signed in user shall be able to start a chat with another user by clicking the 'Start a Chat' button located in the other users profile.
* While a signed in user is editing their profile, they shall tick 'Agree to terms and conditions' checkbox before they can press 'Update' button to update their profile.
* The users should be able to follow other users.
* The system should display interactions data in the user’s profile page, such as the amount of upvotes received, the amount of downvotes received, the amount of questions answered, the amount of questions asked, the badges received and relevant information about each badge.
## 3.11 Activity Stream
* The user should be able to see other users' posts through the latest activities in a learning space.
* Last four activities in learning space shall be displayed under “Learner Activities” section
## 3.12 Reports
* A user shall be able to report the contents of a topic post if they find it offensive or off-topic. 
* An administrator shall be able to view the reports made by users. 
## 3.13 Annotation
* The Co-Learn web application shall implement an annotation repository that adheres to W3 Web Annotation Data Model.
* The navigation bar shall display an annotation button to toggle an annotation form.
* The annotation form shall display an input field for the textual value of the annotation.
* The annotation form shall display a target type field that is updated when an element on the page is clicked.
* The annotation form shall obtain the value of the selected element.
* The annotation target value shall either be an image or a text.
* The annotation form shall send a request to the annotation server when the 'annotate' button is clicked.
* A registered user shall be able to annotate text by highlighting a text value on the page.
* A registered user shall be able to annotate an image by clicking on the image.
* Users shall be able to query the annotation server for a specific annotation by its user ID.
* Users shall be able to query the annotation server for a specific annotation by its date created.
* Users shall be able to query the annotation server for a specific annotation by its type.
* Users shall be able to view their created annotations under ‘My Annotations’ page.
* ‘My Annotations’ page shall display a list of annotations that contain the annotation and the annotated target.
* Users shall be able to annotate a textual body using a text target.
* Users shall be able to annotate a textual body using an image target.
* Users shall be able to annotate an image body using a text target.
* Users shall be able to annotate an image body using an image target.

# 4.0 Non-Functional Requirements
* A person who signs up for the first time and has spent an hour browsing the learning spaces shall be able to perform standard leaning space operations. 
* The application shall be available to all users regardless of location. 
* The application shall be available to all users any time. 
* The user passwords shall be saved in the database in an encrypted manner.