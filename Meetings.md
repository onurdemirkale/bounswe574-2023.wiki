## Meeting 1 - 09.10.2022

### Agenda

* Recurring meetings
* Infrastructure setup
* Infrastructure as code
* CI/CD
* Branch management
* Linting
* Starter codebase
* Serving static assets / nginx proxy

### Action Items

* We will have a recurring meeting on Thursdays after the Quality Assurance course. 
* Cem will create issues.
* Hammad will create a README file.
* Onur will take notes on meetings.
* Onur will research and document the W3C Acitvity Streams.
* Hammad will research and document W3C Web Annotation Data Model.
* Serdar will research and document WikiData.
* We will possibly use Pycharm as our code editor. We will research our linting/formatting options to ensure that there are no changes on the repository due to formatting.
* We will research and possibly use trunk based development.
* We will use AWS for deployment. Onur will help and guide with deployment options.
* As time progresses we will check CI/CD pipelines and implement a pipeline if feasible. 





## Meeting 2 - 16.10.2022

### Agenda

* Local Project Setup and Deployment
* Discussion on Activity Stream
* Discussion on General Requirements
* Discussion on Git strategy

### Action Items
* We will analyze and merge our general requirements from 573 to 574 in the Requirements wiki.
* We will analyze and add requirements about Activity Streams in the Requirements Wiki.
* We will create feature-wise branches and push code into them. After this, a pull request will be created, reviewed, and then merged into the `main` branch.





## Meeting 3 - 23.10.2022

### Agenda

* Discuss activity streams. 
* Discuss scenarios and high-level mock-ups. 
* Discuss the annotation model. 
* Discuss project initialization and creating modular Django apps. 
* Discuss the project plan.


### Action Items

* Updated the project plan. Implemented a Gantt diagram.
* Project has been separated into modular Django apps.
* Obtained mock-ups from SWE573 to build on. Created issues for generating high-level mock-ups and assigned them. The work is in progress.
* The annotation model has been discussed. The progress is behind schedule.
* Discussed activity streams. Activity streams will be both implemented in the learning space page and the explore page. The learning space page will feature a detailed overview of the latest activity whereas the explore page will focus showing trending activities and the activity of the users followed.


## Meeting 4 - 31.10.2022

### Agenda

* Discuss annotation examples.
* Discuss the devised annotation specification model and ask questions about the model during the lecture. Can we deviate from the W3 Annotation Data Model Specification?
* Discuss deployment.

### Action Items

* The application will be deployed on AWS by Onur. The application will be deployed on an AWS ECS Fargate container and a Postgres database will be created through RDS.
* Selectors and JsonLD format will be researched. JsonLD is link data. 
* PyLD will be researched.
* Activity Streams 2.0 will be researched. We will look for frameworks that implements Activity Streams 2.0.

## Meeting 5 - 7.11.2022

### Agenda

* Discuss the framework to be used for annotation model.
* Discuss the devised annotation specification model. Which selector should be used?

### Action Items

* Fragment selector will be used as the selector. Annotation model specification will be updated.
* Requirements on annotation model will be devised.
* Annotation server will be implemented using the Node.js framework. MongoDB database will be used.

## Meeting 6 - 14.11.2022

### Agenda

* Discuss branch management strategy.
* Discuss automated tests and formatting.
* Assign issues.

### Action Items

* Trunk-based development will be used as branch management strategy.
* GitHub actions will be used to generate workflows.
* A workflow will be generated to run automated tests on pull requests.
* A workflow will be generated to run automated formatting on pull requests.
* Hammad will take responsibility for the annotation server.
* Serdar will take responsibility for the quizzes functionality.
* Anıl will take responsibility for the chat functionality.
* Onur will take responsibility for setting up automated workflows through GitHub actions.
* Onur and Cem will work on implementing the annotation model on the server side and will discuss how it will be implemented for the client side.

## Meeting 7 - 21.11.2022

### Agenda

* Discuss how the annotations will be generated on the client side. Will the user fill out a form? Will the user use a rich text editor?

### Action Items

* The annotations will be generated using forms on the client side. The forms will be navigated using drop downs to create annotations with varying types.

## Meeting 8 - 5.12.2022

### Agenda 

* Discuss how the annotations will be generated on the client side. The forms option is not valid. Cem used a toggle to enable a selector. 

### Action Items

* Decided to prototype an XPath function using JavaScript. If the XPath of an element can be printed out, the XPath Selector can be used for the Annotation Model. 

## Meeting 9 - 12.12.2022

### Agenda

* 

### Action Items